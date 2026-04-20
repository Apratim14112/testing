# Deploying Dermalyze

Recommended setup:

- Backend: Railway or Render using `backend/Dockerfile`
- Frontend: Vercel using the Vite project in `frontend`
- Database: the current app uses SQLite at `backend/data/app.db`; attach persistent storage for production
- Secrets: set blockchain and Pinata values only on the backend service

## Backend

Deploy the `backend` folder as a Docker service.

Required environment variables:

```bash
PRIVATE_KEY=...
WALLET_ADDRESS=...
INFURA_URL=...
PINATA_API_KEY=...
PINATA_SECRET_API_KEY=...
CONTRACT_ADDRESS=...
CONTRACT_ABI_JSON=...
CONTRACT_DEPLOY_BLOCK=0
MODEL_VERSION=v1.0
MODEL_DIR=/app/model
```

Do not put these in the frontend. `PRIVATE_KEY` must stay server-side only.

If the host supports persistent disks or volumes, mount one to:

```text
/app/data
```

This preserves `app.db` across deploys and restarts.

## Frontend

Deploy the `frontend` folder as a Vite app.

Build command:

```bash
npm run build
```

Output directory:

```text
dist
```

Set this frontend environment variable to the public backend URL:

```bash
VITE_API_URL=https://your-backend-domain.example.com
```

## Production Flow

1. User uploads an image in the frontend.
2. Frontend sends it to `POST /api/predict`.
3. Backend runs the model and immediately returns `reportId`.
4. Backend uploads JSON to Pinata IPFS.
5. Backend stores `reportId`, `jsonCID`, and JSON hash on Sepolia.
6. Backend uploads the PDF report to IPFS.
7. Frontend polls `GET /api/report-status/<reportId>`.
8. UI shows `JSON CID`, `PDF CID`, `JSON Hash`, and `Tx Hash`.

