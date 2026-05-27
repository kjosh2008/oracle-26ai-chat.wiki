# Deployment Guide

## Local Development

```bash
npm install
npm run dev
# http://localhost:3000
```

## Docker

```bash
docker build -t oracle-chat .
docker run -p 3000:3000 oracle-chat
```

## Cloud Run

```bash
gcloud run deploy oracle-frontend \
  --source . \
  --region northamerica-northeast1 \
  --allow-unauthenticated
```

## Environment Variables

- `NEXT_PUBLIC_API_URL` — Backend API endpoint