# Infrastructure

This folder owns deployment, hosting, environment, and service-topology documentation shared across JOB-PATH applications. Runtime source remains inside `frontend`, `backend`, and `Python`.

No provider-specific deployment manifests are currently committed. Add Docker, CI/CD, or hosting configuration here when it is introduced instead of mixing it with application source.

## Service Topology

| Service | Runtime entry | Local port | Production output |
| --- | --- | ---: | --- |
| Frontend | `frontend/src/main.tsx` | `5173` | `frontend/dist/` |
| Express API | `backend/src/server.ts` | `5000` | `backend/dist/` |
| FastAPI/ML | `Python/app/main.py` via `app.main:app` | `8000` | Python application source |

The frontend calls the Express API through `VITE_API_URL` and the FastAPI password routes through `VITE_PASSWORD_API_URL`. The Express recommendation module calls FastAPI through `ML_SERVICE_URL`.

## Health Checks

- Express API: `GET /api/test`
- FastAPI service: `GET /health`
- Recommendation service: `GET /ml/health`

## Environment Contract

### Frontend build variables

- `VITE_API_URL`: public Express API origin
- `VITE_PASSWORD_API_URL`: public FastAPI origin

These values are embedded during the Vite build and must be configured in the frontend hosting environment.

### Backend runtime variables

- `PORT`: Express listen port, default `5000`
- `MONGO_CONNECTION_STRING`: primary MongoDB connection string
- `MONGO_URI`: fallback MongoDB connection string
- `JWT_SECRET`: signing secret for authentication and recovery tokens
- `FRONTEND_URL`: comma-separated allowed frontend origins
- `MONGO_DNS_SERVER`: optional DNS override
- `ML_SERVICE_URL`: FastAPI recommendation base URL ending in `/ml`
- `RECOMMENDER_FEEDBACK_PATH`: feedback JSONL path
- `NODE_ENV`: use `production` for secure authentication cookies

### Python runtime variables

- `ML_MODEL_PATH`: optional override for the persisted recommendation model JSON

Without an override, the Python service reads `backend/data/recommendation-model.v3.json`.

## Deployment Requirements

- Serve `frontend/dist` as a single-page application with history fallback to `index.html`. On Vercel this is handled by `frontend/vercel.json`, which rewrites every path that is not a static file to `index.html`, so direct links and page refreshes on routes such as `/careers` work.
- Keep Express and FastAPI behind HTTPS in production.
- Set `FRONTEND_URL` to the deployed frontend origin so credentialed CORS requests succeed.
- Set frontend API URLs before building, not only at runtime.
- Preserve `backend/data` when deployments need trained model artifacts or feedback files to survive restarts.
- Never commit `.env` files, database credentials, JWT secrets, or provider tokens.

## Future Infrastructure Files

Appropriate additions include:

- `docker/` or root compose definitions for local multi-service startup
- provider manifests for frontend, Express, and FastAPI deployments
- CI workflows for builds and tests
- environment templates containing variable names but no secrets
- release and rollback documentation

Keep provider-specific instructions next to their manifests and update the root [`README.md`](../README.md) when setup commands change.
