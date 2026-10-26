---
name: "large-timeseries-echarts"
description: "Use when plotting large time series in React with ECharts, such as seismic waveforms with 100k+ samples, live streams or record sections: worker downsampling, binary FastAPI data."
metadata:
  skill-author: Martanto
---

# Large time series with ECharts

The worker owns the full samples and returns a min-max downsample of the visible window. ECharts only ever renders about 2 points per pixel of chart width (~4,000 points), at every zoom level.

```
FastAPI ──binary Float32──► Worker (all samples)
                              │  min-max of visible window
                              ▼  ~2 × chart width points
useWaveform() ◄── ~4k pts ── Comlink.transfer (zero-copy)
   ▼
ECharts (canvas) ── dataZoom ──► request new window
```

## Rules

1. **Min-max, not LTTB.** Keep the lowest and highest sample per pixel column so spikes, onsets and amplitude envelopes survive. LTTB can drop extremes.
2. **Binary, not JSON.** Float32 bytes (`application/octet-stream`): 1M samples ≈ 4 MB vs ~15–20 MB JSON.
3. **No timestamp arrays.** `t = starttime + i / sampling_rate`; send start time and rate in headers.
4. **Times as Float64 epoch seconds, in UTC.** Float32 rounds epoch times to ~2 minutes.
5. **ECharts extras off:** `animation: false`, `showSymbol: false`, no `sampling`, `filterMode: "none"` on dataZoom.
6. **Debounce dataZoom** ~50 ms; keep a separate low-res series for the slider.
7. **Raw samples never in React state or the TanStack Query cache.** Only the worker holds them; cap loaded traces with an LRU (~20). 24 h at 100 Hz ≈ 35 MB per channel.
8. **Tree-shake ECharts** via `echarts/core` in `components/charts/echarts.ts`; use one `EChart.tsx` wrapper (init, ResizeObserver, dispose, theme from `@theme` CSS variables; re-create on dark-mode change).

## Files

```
src/
├── workers/waveform.worker.ts
├── components/charts/{echarts.ts, EChart.tsx, chartTheme.ts}
├── lib/realtime/socket.ts          # only for live streams
└── features/waveforms/
    ├── api.ts
    ├── hooks.ts                    # useWaveform, useLiveWaveform, toPairs
    ├── components/WaveformChart.tsx
    └── index.ts
```

Packages: `echarts`, `comlink`. Add `comlink-worker-pool` when more than ~8 traces update together.

## FastAPI endpoint

```python
@router.get("/waveforms/{trace_id}/data")
def waveform_data(trace_id: str):
    tr = load_trace(trace_id)  # e.g. ObsPy Trace
    return Response(
        content=tr.data.astype(np.float32).tobytes(),
        media_type="application/octet-stream",
        headers={
            "X-Start-Time": str(tr.stats.starttime.timestamp),
            "X-Sampling-Rate": str(tr.stats.sampling_rate),
        },
    )
```

Cross-origin (no Vite proxy): add both headers to CORS `expose_headers`.

## Worker

```ts
// workers/waveform.worker.ts
import * as Comlink from "comlink";

let data = new Float32Array(0);
let t0 = 0,
  fs = 100;

const api = {
  async load(url: string) {
    const res = await fetch(url);
    t0 = Number(res.headers.get("X-Start-Time"));
    fs = Number(res.headers.get("X-Sampling-Rate"));
    data = new Float32Array(await res.arrayBuffer());
    return { length: data.length, start: t0, end: t0 + data.length / fs };
  },
  window(from: number, to: number, px: number) {
    const s = Math.max(0, Math.floor((from - t0) * fs));
    const e = Math.min(data.length, Math.ceil((to - t0) * fs));
    const step = Math.max(1, (e - s) / px);
    const out = new Float64Array(Math.ceil((e - s) / step) * 4);
    let k = 0;
    for (let i = s; i < e; i += step) {
      const end = Math.min(e, Math.floor(i + step));
      let lo = Math.floor(i),
        hi = lo;
      for (let j = lo; j < end; j++) {
        if (data[j] < data[lo]) lo = j;
        if (data[j] > data[hi]) hi = j;
      }
      const [a, b] = lo < hi ? [lo, hi] : [hi, lo];
      out[k++] = t0 + a / fs;
      out[k++] = data[a];
      out[k++] = t0 + b / fs;
      out[k++] = data[b];
    }
    const res = out.slice(0, k);
    return Comlink.transfer(res, [res.buffer]);
  },
};
Comlink.expose(api);
export type WaveformApi = typeof api;
```

## Hook

```ts
import WaveformWorker from "@/workers/waveform.worker?worker";

export function useWaveform() {
  const ref = useRef<Comlink.Remote<WaveformApi>>();
  useEffect(() => {
    const w = new WaveformWorker();
    ref.current = Comlink.wrap<WaveformApi>(w);
    return () => w.terminate();
  }, []);
  return ref;
}

export const toPairs = (f: Float64Array) => {
  const p: [number, number][] = [];
  for (let i = 0; i < f.length; i += 2) p.push([f[i] * 1000, f[i + 1]]);
  return p;
};
```

## ECharts

```ts
const meta = await api.load(`/api/waveforms/${traceId}/data`);
chart.setOption({
  animation: false,
  xAxis: { type: "time" },
  yAxis: { type: "value", scale: true },
  dataZoom: [
    { type: "inside", filterMode: "none" },
    { type: "slider", filterMode: "none" },
  ],
  series: [
    {
      type: "line",
      showSymbol: false,
      lineStyle: { width: 1 },
      data: toPairs(
        await api.window(meta.start, meta.end, chart.getWidth() * 2),
      ),
    },
  ],
});
chart.on(
  "dataZoom",
  debounce(async () => {
    const dz = (chart.getOption().dataZoom as any[])[0];
    const pts = await api.window(
      dz.startValue / 1000,
      dz.endValue / 1000,
      chart.getWidth() * 2,
    );
    chart.setOption({ series: [{ data: toPairs(pts) }] });
  }, 50),
);
```

## Live streams

TanStack Query is not used for streams. FastAPI pushes samples over a WebSocket → `lib/realtime/socket.ts` (reconnect with backoff) → worker ring buffer → `window()` on each `requestAnimationFrame`.

```ts
const cap = fs * 60 * 10; // 10 min
const ring = new Float32Array(cap);
let head = 0,
  filled = 0;
function push(samples: Float32Array) {
  for (let i = 0; i < samples.length; i++) {
    ring[head] = samples[i];
    head = (head + 1) % cap;
  }
  filled = Math.min(cap, filled + samples.length);
}
```

## Record sections (many traces)

One worker, one `window()` call per trace for the shared time range. Switch to `comlink-worker-pool` above ~8 simultaneously updating traces.
