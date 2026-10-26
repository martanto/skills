# Reverse Proxy and CORS for TUS

## Routing

```text
/api/v1/*   → FastAPI (uvicorn)
/uploads/*  → TUS server (tusd)
```

Internal hooks (`/internal/tus/*`) are called by tusd over the private network and are not routed from the public proxy.

## nginx sketch

```nginx
location /uploads/ {
    proxy_pass http://127.0.0.1:8080/uploads/;
    proxy_http_version 1.1;
    proxy_request_buffering off;          # stream request bodies
    proxy_buffering off;
    client_max_body_size 0;               # enforce limits in the creation hook instead
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host  $host;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
}
```

Preserve `Tus-Resumable`, `Upload-Offset`, `Upload-Length`, `Upload-Metadata`, `Upload-Defer-Length`, and `Content-Type: application/offset+octet-stream`.

## tusd flags (illustrative)

```text
tusd -upload-dir=<staging> -base-path=/uploads/ -behind-proxy \
     -hooks-http=http://127.0.0.1:8000/internal/tus/hooks \
     -hooks-http-forward-headers=Authorization,Cookie \
     -hooks-enabled-events=pre-create,post-create,post-finish,post-terminate
```

`-behind-proxy` and `-base-path` make `Location` URLs use the public host and path. Forward the caller's credentials to the hook if hooks authorize the end user, and add a server-to-server secret if hooks authenticate the TUS server.

## Browser CORS

Allow origins explicitly (no `*` with credentials). Required values:

| Header | Value |
|---|---|
| `Access-Control-Allow-Methods` | `POST, GET, HEAD, PATCH, DELETE, OPTIONS` |
| `Access-Control-Allow-Headers` | `Authorization, Origin, X-Requested-With, Content-Type, Upload-Length, Upload-Offset, Tus-Resumable, Upload-Metadata, Upload-Defer-Length, Upload-Concat, X-HTTP-Method-Override` |
| `Access-Control-Expose-Headers` | `Upload-Offset, Location, Upload-Length, Tus-Version, Tus-Resumable, Tus-Max-Size, Tus-Extension, Upload-Metadata` |
| `Access-Control-Max-Age` | `86400` |

Apply CORS at the TUS server or proxy for `/uploads/`; the FastAPI app's own CORS (outer middleware) covers `/api/v1`.

## Checklist

- [ ] TUS headers pass through unchanged
- [ ] Public `Location` URLs match the externally visible base path
- [ ] Body size and timeouts allow the largest permitted upload; limits enforced in the creation hook
- [ ] Request buffering disabled on the upload route
- [ ] Hook endpoint reachable by tusd only
- [ ] CORS methods and exposed headers include the TUS set
- [ ] Staging path shared by tusd and workers
