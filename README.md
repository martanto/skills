# Claude/Copilot Skills

Claude/Copilot skills for development workflows.

## What this repo contains

This repository stores skill definitions and optional reference files used to guide agent behavior for specific tasks. Each skill lives in `skills/<skill-name>/SKILL.md`; detailed rules can be added under that skill's `references/` directory.

Current skills:
- `bahasa-indonesia`: Writes and edits clear, inclusive Indonesian content using plain-language, EYD, accessibility, trauma-informed, and RASA principles.
- `google-python-docstrings`: Writes, fixes, and standardizes Python docstrings in Google style.
- `obspy`: Write, debug, and explain Python code using the ObsPy seismology framework.
- `large-timeseries-echarts`: Handles large React/ECharts time series with FastAPI binary data, worker downsampling, and efficient rendering.
- `react-fastapi-frontend`: Scaffolds, extends, reviews, and refactors React + Vite + TypeScript frontends for FastAPI using TanStack Router, TanStack Query, Tailwind v4, and feature-based architecture.
- `fastapi-architecture`: Designs and reviews layered FastAPI backends (domain/application/infrastructure/entrypoints) with unit of work, SQLAlchemy, auth, settings, CLI, and tests.
- `fastapi-error-handling`: Shared error base, status mapping, three JSON error contracts, request IDs, debug diagnostics, and logging for FastAPI.
- `fastapi-jobs-outbox` *(opt-in)*: arq workers, transactional outbox, dispatcher, retry/cancellation policy, and schedules for FastAPI.
- `fastapi-tus-uploads` *(opt-in)*: Resumable TUS uploads (tusd) with authenticated hooks, staging, and idempotent completion.
- `fastapi-cashews-caching` *(opt-in)*: Read-through route caching with cashews, tags, and CLI invalidation.
- `writing`: Improves prose by removing vague, cliché, overly promotional, and formulaic AI writing patterns.


## Skill details

| Skill | Example request |
|---|---|
| `bahasa-indonesia` | "Tulis ulang pesan error ini dalam Bahasa Indonesia yang jelas, inklusif, dan tidak menyalahkan pengguna. Pertahankan maknanya dan beri langkah berikutnya." |
| `google-python-docstrings` | "Add Google-style docstrings to all public functions in this file. Include `Args`, `Returns`, and `Raises` sections where applicable, and add a short `Example` for each function." |
| `obspy` | "Download 10 minutes of BHZ waveforms from IRIS for station IU.ANMO after the 2023 Turkey earthquake, remove the instrument response, bandpass filter between 0.05–0.5 Hz, and plot the result." |
| `large-timeseries-echarts` | "Display a 24-hour seismic waveform with 1 million samples in React using FastAPI binary data, a Comlink worker, min-max downsampling, and ECharts." |
| `react-fastapi-frontend` | "Add a typed station feature to my React + Vite + TypeScript app using TanStack Router, TanStack Query, Tailwind v4, MSW, and the FastAPI OpenAPI schema." |
| `fastapi-architecture` | "Add an `archives` feature to my FastAPI app: domain entity, repository, service, `/api/v1` router with permissions, an arq ingestion job via the outbox, and tests." |
| `fastapi-error-handling` | "Replace raw `HTTPException(404)` with domain errors, an inheritance-aware status map, a validation error contract, and `X-Request-ID` correlation." |
| `fastapi-jobs-outbox` | "Let users submit an extraction job through `POST /api/v1/jobs`, store it with an outbox row, and process it with an arq worker with retries." |
| `fastapi-tus-uploads` | "Add resumable uploads for large miniSEED files using tusd, authenticated hooks, staging, and an ingestion job." |
| `fastapi-cashews-caching` | "Cache `GET /api/v1/volcano/{code}` with cashews, tag the entries, and add a CLI command to clear them." |
| `writing` | "Revise this landing-page copy to use specific headings and direct prose. Remove slogans, vague claims, and formulaic contrasts." |


## Installing

### Using `npx` (recommended)

Install all skills quickly using `npx`:

```bash
npx skills add martanto/skills
```

### Direct clone and copy (manual)

This command installs the `martanto/skills` package and adds the contained skills to your local skills directory.

Clone the repo and copy the skills into your Claude Code user skills directory:

**macOS / Linux**
```bash
git clone https://github.com/martanto/skills.git
cp -r skills/skills/* ~/.claude/skills/
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/martanto/skills.git
Copy-Item -Recurse skills\skills\* "$env:USERPROFILE\.claude\skills\"
```

Restart Claude Code — all skills will be available immediately.

### Install a single skill

```bash
git clone https://github.com/martanto/skills.git
cp -r skills/skills/google-python-docstrings ~/.claude/skills/
```

Replace `google-python-docstrings` with `obspy`, `large-timeseries-echarts`, `react-fastapi-frontend`, or any `fastapi-*` skill to install another skill.

### Keep skills up to date

```bash
cd skills
git pull
cp -r skills/* ~/.claude/skills/
```

### Manual install via `settings.json`

Add the `skills/` folder path directly to your Claude Code `settings.json` (or `settings.local.json` for personal use):

```json
{
  "skills": [
    {
      "type": "directory",
      "path": "/path/to/cloned/skills/skills"
    }
  ]
}
```

To install a single skill:

```json
{
  "skills": [
    {
      "type": "file",
      "path": "/path/to/cloned/skills/skills/google-python-docstrings/SKILL.md"
    }
  ]
}
```

After updating `settings.json`, restart Claude Code for the changes to take effect.

## Contributing new skills

When adding another skill:

1. Create `skills/<skill-name>/SKILL.md`.
2. Add optional references under `skills/<skill-name>/references/`.
3. Include YAML frontmatter with `name`, `description`, and `metadata.skill-author`.
4. Keep rules concrete, trigger-focused, and example-driven.
5. Update this README with the new skill name, purpose, and an example request.

## License

Add your preferred license information here.
