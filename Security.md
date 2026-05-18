This page covers the security and abuse-protection rules that matter most for UniSearch.

## Main risks

- Spam requests against search and ranking endpoints.
- Expensive POST requests overloading the backend.
- Oversized request bodies.
- Public access to operational endpoints.
- Misconfigured reverse proxy headers.
- Accidentally committed secrets or local environment files.
- Public Redis exposure.

## Required baseline

- Keep `RATE_LIMIT_ENABLED=1` in hosted environments.
- Keep Redis private.
- Set a long random `OPS_ADMIN_TOKEN` before exposing backend operations endpoints.
- Do not commit `.env` files.
- Do not expose `/ops/*`, `/metrics`, or `/health?warmup=1` publicly.
- Keep `TRUST_X_FORWARDED_FOR=0` unless the backend only receives traffic from a trusted reverse proxy.
- Keep backend and proxy request body limits aligned.

## Important environment variables

```env
OPS_ADMIN_TOKEN=
OPS_ADMIN_HEADER=X-UniSearch-Ops-Token
REQUEST_BODY_MAX_BYTES=131072
RATE_LIMIT_ENABLED=1
GLOBAL_RATE_LIMIT_REQUESTS=600
GLOBAL_RATE_LIMIT_WINDOW_SEC=60
EXPENSIVE_RATE_LIMIT_REQUESTS=120
EXPENSIVE_RATE_LIMIT_WINDOW_SEC=60
TRUST_X_FORWARDED_FOR=0
TRUSTED_PROXY_IPS=
```

## Endpoints to protect

Operational endpoints:

```text
/ops/*
/metrics
/health?warmup=1
```

Expensive endpoints:

```text
POST /universities/ai-sort
POST /universities/{id}/uni-chance
POST /universities/{id}/roi
POST /exams/validate
POST /languages/validate
POST /ops/warmup
```

## Manual abuse checks

- [ ] Spam normal GET endpoints and confirm the app stays stable.
- [ ] Spam expensive POST endpoints and confirm `429 Too Many Requests`.
- [ ] Check `Retry-After` response header.
- [ ] Check `X-RateLimit-Limit` response header.
- [ ] Check `X-RateLimit-Remaining` response header.
- [ ] Check `X-RateLimit-Window` response header.
- [ ] Send oversized request body and confirm `413 Request body too large`.
- [ ] Open `/ops/*` without token and confirm it is blocked.
- [ ] Open `/metrics` without token and confirm it is blocked when metrics are enabled.
- [ ] Open `/health?warmup=1` without token and confirm it is blocked.
- [ ] Verify frontend CORS origins are correct.
- [ ] Verify Redis is not publicly reachable.

## Reverse proxy rules

Prefer same-domain routing:

```env
UNISEARCH_API_BASE_URL=/api
```

This avoids broad CORS rules and simplifies deployment.

If using `X-Forwarded-For`, only trust it when:

- the backend is reachable only through the proxy
- the proxy IP is listed in `TRUSTED_PROXY_IPS`
- direct public access to the backend is blocked

If this is misconfigured, clients may spoof IP headers and weaken rate limiting.

## Secrets checklist

Never commit:

- `.env`
- API keys
- cookies
- auth tokens
- local IPs if private
- generated dumps
- logs with personal data
- Sentry DSN if private

## Before public deployment

- [ ] `OPS_ADMIN_TOKEN` is set.
- [ ] `FRONTEND_ORIGINS` contains only real frontend origins.
- [ ] Redis has no public port.
- [ ] Operational endpoints are blocked by proxy or private network.
- [ ] Rate limiting is enabled.
- [ ] Request body limits are aligned between proxy and backend.
- [ ] `TRUST_X_FORWARDED_FOR` is configured safely or disabled.
- [ ] `frontend/env.js` is generated for the deployed API path.
