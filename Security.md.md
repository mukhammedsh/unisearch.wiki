# Security

UniSearch must stay safe against spam, expensive requests, exposed admin endpoints, and accidental data leaks.

## Main rules

- Keep `RATE_LIMIT_ENABLED=1`.
- Keep `OPS_ADMIN_TOKEN` secret.
- Do not expose `/ops/*`, `/metrics`, or `/health?warmup=1` publicly.
- Do not commit `.env` files.
- Do not expose Redis publicly.
- Keep `TRUST_X_FORWARDED_FOR=0` unless the backend is behind a trusted reverse proxy.
- Keep request body limits aligned between backend and proxy.

## Important endpoints to protect

- `/ops/*`
- `/metrics`
- `/health?warmup=1`
- `/universities/ai-sort`
- `/universities/{id}/uni-chance`
- `/universities/{id}/roi`
- `/exams/validate`
- `/languages/validate`

## Abuse checks

- [ ] Spam normal GET endpoints
- [ ] Spam expensive POST endpoints
- [ ] Send oversized request bodies
- [ ] Check rate limit headers
- [ ] Check unauthorized ops endpoints
- [ ] Check CORS origins