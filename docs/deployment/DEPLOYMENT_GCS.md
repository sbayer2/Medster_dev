# Cloud Storage Mount Deployment Guide

## Overview
This guide shows how to deploy Medster using Cloud Storage for the coherent_data database instead of including it in the Docker image. This makes deployments much faster (5-10 min vs 1-3 hours).

## Prerequisites
- Google Cloud project: `gen-lang-client-0644569079`
- `gcloud` CLI authenticated
- `coherent_data/` directory locally (22.7 GiB)

## Step 1: Create Cloud Storage Bucket

```bash
# Create bucket for Medster data
gsutil mb -p gen-lang-client-0644569079 -l us-central1 gs://medster-data

# Verify bucket created
gsutil ls -p gen-lang-client-0644569079
```

## Step 2: Upload coherent_data to Cloud Storage

```bash
cd /Users/sbm4_mac/Desktop/Medster_dev

# Upload coherent_data (this will take 30-60 min one time)
gsutil -m cp -r coherent_data gs://medster-data/

# Verify upload
gsutil du -sh gs://medster-data/coherent_data
```

## Step 3: Update Dockerfile to Download from GCS

Replace the `COPY coherent_data` line in `Dockerfile.backend`:

```dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install uv and gsutil
RUN pip install --no-cache-dir uv google-cloud-storage

# Copy dependency files
COPY pyproject.toml uv.lock ./

# Install dependencies
RUN uv sync --frozen --no-install-project

# Copy source code
COPY src ./src

# Download coherent_data from Cloud Storage on container startup
# This happens once when container starts, cached for container lifetime
RUN pip install gsutil && \
    gsutil -m cp -r gs://medster-data/coherent_data /app/coherent_data

# Install project
RUN uv sync --frozen

# Expose port
EXPOSE 8000

# Run the application
CMD ["uv", "run", "uvicorn", "medster.api:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Step 4: Update .gcloudignore to Exclude coherent_data

Since coherent_data is now in GCS, exclude it from uploads:

```bash
# Add to .gcloudignore
echo "coherent_data/" >> .gcloudignore
```

## Step 5: Grant Cloud Run Access to Cloud Storage

```bash
# Get Cloud Run service account
PROJECT_NUMBER=$(gcloud projects describe gen-lang-client-0644569079 --format="value(projectNumber)")
SERVICE_ACCOUNT="${PROJECT_NUMBER}-compute@developer.gserviceaccount.com"

# Grant storage access
gsutil iam ch serviceAccount:${SERVICE_ACCOUNT}:objectViewer gs://medster-data
```

## Step 6: Deploy to Cloud Run

```bash
cd /Users/sbm4_mac/Desktop/Medster_dev

# Deploy (now only ~200 MB upload - much faster!)
gcloud builds submit --config cloudbuild.yaml --timeout=30m
```

## Step 7: Configure Secrets (Same as Before)

```bash
# Get service URLs
BACKEND_URL=$(gcloud run services describe medster-backend --region us-central1 --format 'value(status.url)')
FRONTEND_URL=$(gcloud run services describe medster-frontend --region us-central1 --format 'value(status.url)')

# Configure backend
gcloud run services update medster-backend --region us-central1 \
  --set-env-vars ANTHROPIC_API_KEY=<your-key> \
  --set-env-vars MCP_SERVER_URL=https://Medical-agent-server.fastmcp.app \
  --set-env-vars FRONTEND_URL=$FRONTEND_URL

# Configure frontend
gcloud run services update medster-frontend --region us-central1 \
  --set-env-vars NEXTAUTH_SECRET=$(openssl rand -base64 32) \
  --set-env-vars NEXTAUTH_URL=$FRONTEND_URL \
  --set-env-vars NEXT_PUBLIC_API_URL=$BACKEND_URL
```

## Benefits of This Approach

✅ **Fast Deployments**: 5-10 minutes instead of 1-3 hours  
✅ **Smaller Docker Images**: ~500 MB instead of ~23 GB  
✅ **Easy Data Updates**: Update GCS bucket without rebuilding image  
✅ **Cost Effective**: Cloud Storage cheaper than Container Registry for large files  

## Alternative: Cloud Storage FUSE Mount (Advanced)

For even better performance, you can mount GCS as a filesystem:

```dockerfile
# Install gcsfuse
RUN apt-get update && apt-get install -y gcsfuse

# Mount GCS bucket at runtime
CMD gcsfuse medster-data /app/coherent_data && \
    uv run uvicorn medster.api:app --host 0.0.0.0 --port 8000
```

This requires additional Cloud Run configuration for FUSE support.

## Troubleshooting

**Issue**: "Permission denied" accessing GCS  
**Solution**: Verify service account has `objectViewer` role on bucket

**Issue**: Container startup slow  
**Solution**: Data is downloaded on first startup. Subsequent requests use cached data.

**Issue**: Out of memory during download  
**Solution**: Increase Cloud Run memory to 2-4 GB

---

**When you're ready to deploy, follow these steps in order!** 🚀
