# Validation — Foundation

Phase: 0 · Date: 2026-05-24

## Exit criteria (from roadmap)

> Can POST a JSONL trajectory, see it stored in S3 and Postgres, trigger critic attribution, and query per-agent scores via API.

Note: The full Phase 0 exit criteria includes critic attribution (0.5) and status tracking (0.6), which are deferred. For this scoped phase, the exit criteria is: **Can POST a JSON trajectory, see it stored in S3 and Postgres, and retrieve it via API with idempotent deduplication enforced.**

## Merge checklist

- [ ] All task groups in `plan.md` complete (Groups 1–4)
- [ ] Tests green (`uv run pytest` — unit and integration)
- [ ] Type check clean (`uv run mypy src/`)
- [ ] Lint clean (`uv run ruff check . && uv run ruff format --check .`)
- [ ] Docker Compose launches full local stack (`docker compose up` — API, Postgres, Redis, MinIO all healthy)
- [ ] Example JSON trajectory included (`examples/sample-trajectory.json`) and works end-to-end
- [ ] FastAPI OpenAPI spec accessible at `/docs` and accurately reflects all endpoints
- [ ] RLS policies verified with multi-tenant test (tenant A cannot see tenant B's data)
- [ ] Idempotent ingestion verified (duplicate POST returns 200 with existing trajectory, no new row created)
- [ ] Unknown `schema_version` rejected with clear error (4xx response, descriptive message)

## How to verify

**Local stack smoke test:**

```bash
docker compose up -d
# Wait for services to be healthy, then verify
curl -sf http://localhost:8000/health          # Health check — DB, Redis, MinIO all connected
curl -s http://localhost:8000/docs | head -5   # OpenAPI spec accessible
```

**End-to-end ingestion test:**

```bash
# POST the example trajectory (JSON envelope)
curl -X POST http://localhost:8000/api/v1/trajectories \
  -H "Authorization: Bearer <test-api-key>" \
  -H "Content-Type: application/json" \
  -d @examples/sample-trajectory.json

# Verify it's stored (should return the trajectory metadata)
curl http://localhost:8000/api/v1/trajectories/<id> \
  -H "Authorization: Bearer <test-api-key>"

# POST the same trajectory again (should return existing, not create duplicate)
curl -X POST http://localhost:8000/api/v1/trajectories \
  -H "Authorization: Bearer <test-api-key>" \
  -H "Content-Type: application/json" \
  -d @examples/sample-trajectory.json
# Verify response matches first POST (same ID, same data)
```

**Verify S3/MinIO storage:**

```bash
# Confirm raw trajectory blob was stored in MinIO with tenant-namespaced key
mc ls minio/oculon/<tenant_id>/<trajectory_id>/raw.jsonl
```

**Automated test suite:**

```bash
uv run pytest tests/ -v --tb=short
uv run mypy src/
uv run ruff check .
```

Spot-check the OpenAPI spec at `http://localhost:8000/docs` to confirm the trajectory ingestion and retrieval endpoints are documented with correct request/response schemas.
