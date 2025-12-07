# Google Cloud Deployment Guide

## Pre-Deployment Checklist

### 1. CORS Configuration ✅
**File**: `src/medster/api.py`  
**Status**: Updated to support production URLs via `FRONTEND_URL` environment variable

The backend now accepts CORS requests from:
- `http://localhost:3000` (local development)
- Production frontend URL (set via `FRONTEND_URL` environment variable)

### 2. Environment Variables & Secrets

#### Backend Secrets (Cloud Run)
Set these in Google Cloud Console or via `gcloud`:

```bash
# Required
ANTHROPIC_API_KEY=<your-anthropic-api-key>
MCP_SERVER_URL=https://Medical-agent-server.fastmcp.app
FRONTEND_URL=https://medster-frontend-<hash>.run.app

# Optional
COHERENT_DATA_PATH=/app/coherent_data/fhir  # If using Docker image approach
```

#### Frontend Secrets (Cloud Run)
```bash
# Required
NEXTAUTH_SECRET=<generate-with: openssl rand -base64 32>
NEXTAUTH_URL=https://medster-frontend-<hash>.run.app
NEXT_PUBLIC_API_URL=https://medster-backend-<hash>.run.app
```

### 3. Coherent Data Storage Strategy

**Current Size**: 9GB (coherent_data directory)

#### Option A: Include in Docker Image (Simplest)
**Pros**: 
- No additional configuration
- Faster access (local filesystem)
- Works with current code

**Cons**:
- Large Docker image (~10GB)
- Slower builds and deployments
- Higher storage costs

**Implementation**: Already configured in `Dockerfile.backend` (copies coherent_data)

#### Option B: Google Cloud Storage (Recommended for Production)
**Pros**:
- Smaller Docker images
- Faster deployments
- Lower storage costs
- Easier to update data independently

**Cons**:
- Requires code changes to use GCS
- Slightly slower data access
- Additional GCS setup

**Implementation Steps**:
1. Upload data to GCS bucket:
   ```bash
   gsutil -m cp -r coherent_data gs://medster-data/
   ```

2. Update `config.py` to use GCS:
   ```python
   from google.cloud import storage
   
   def get_coherent_data_path():
       if os.getenv("USE_GCS") == "true":
           # Download from GCS to /tmp on startup
           # Or use GCS FUSE
           return "/tmp/coherent_data"
       return os.getenv("COHERENT_DATA_PATH", "./coherent_data")
   ```

3. Set environment variable:
   ```bash
   USE_GCS=true
   ```

**Recommendation**: Start with **Option A** (Docker image) for initial deployment, migrate to **Option B** (GCS) if image size becomes an issue.

---

## Deployment Commands

### Step 1: Set Your Google Cloud Project
```bash
export PROJECT_ID=<your-gcp-project-id>
gcloud config set project $PROJECT_ID
```

### Step 2: Enable Required APIs
```bash
gcloud services enable cloudbuild.googleapis.com
gcloud services enable run.googleapis.com
gcloud services enable containerregistry.googleapis.com
```

### Step 3: Deploy Using Cloud Build
```bash
cd /Users/sbm4_mac/Desktop/Medster_dev
gcloud builds submit --config cloudbuild.yaml
```

This will:
1. Build backend Docker image
2. Build frontend Docker image
3. Push images to Google Container Registry
4. Deploy backend to Cloud Run
5. Deploy frontend to Cloud Run

### Step 4: Get Service URLs
```bash
# Get backend URL
gcloud run services describe medster-backend --region us-central1 --format 'value(status.url)'

# Get frontend URL
gcloud run services describe medster-frontend --region us-central1 --format 'value(status.url)'
```

### Step 5: Configure Environment Variables

#### Backend
```bash
gcloud run services update medster-backend \
  --region us-central1 \
  --set-env-vars ANTHROPIC_API_KEY=<your-key> \
  --set-env-vars MCP_SERVER_URL=https://Medical-agent-server.fastmcp.app \
  --set-env-vars FRONTEND_URL=<frontend-url-from-step-4>
```

#### Frontend
```bash
gcloud run services update medster-frontend \
  --region us-central1 \
  --set-env-vars NEXTAUTH_SECRET=<generate-with-openssl-rand-base64-32> \
  --set-env-vars NEXTAUTH_URL=<frontend-url-from-step-4> \
  --set-env-vars NEXT_PUBLIC_API_URL=<backend-url-from-step-4>
```

### Step 6: Verify Deployment
1. Open frontend URL in browser
2. Login (credentials depend on your NextAuth configuration)
3. Test a query: "Find 3 patients with Hypertension"
4. Verify Claude Sonnet 4.5 welcome message appears

---

## Post-Deployment

### Monitoring
```bash
# View backend logs
gcloud run services logs read medster-backend --region us-central1 --limit 50

# View frontend logs
gcloud run services logs read medster-frontend --region us-central1 --limit 50
```

### Scaling Configuration
```bash
# Set min/max instances for backend
gcloud run services update medster-backend \
  --region us-central1 \
  --min-instances 0 \
  --max-instances 10

# Set min/max instances for frontend
gcloud run services update medster-frontend \
  --region us-central1 \
  --min-instances 0 \
  --max-instances 10
```

### Cost Optimization
- **Min instances**: Set to 0 to avoid idle costs
- **Max instances**: Set based on expected load
- **Memory**: Adjust if needed (default 512MB may be low for backend with 9GB data)

```bash
# Increase backend memory to 2GB
gcloud run services update medster-backend \
  --region us-central1 \
  --memory 2Gi
```

---

## Troubleshooting

### Issue: CORS Errors
**Solution**: Verify `FRONTEND_URL` is set correctly in backend environment variables

### Issue: 500 Errors on Backend
**Solution**: Check logs for missing `ANTHROPIC_API_KEY` or data path issues

### Issue: Frontend Can't Connect to Backend
**Solution**: Verify `NEXT_PUBLIC_API_URL` is set correctly in frontend environment variables

### Issue: Large Docker Image Build Timeout
**Solution**: 
1. Increase Cloud Build timeout: `--timeout=30m`
2. Or switch to GCS for coherent_data (Option B above)

---

## Security Checklist

- [ ] `ANTHROPIC_API_KEY` stored as secret (not in code)
- [ ] `NEXTAUTH_SECRET` generated securely (32+ random bytes)
- [ ] CORS configured to only allow your frontend domain
- [ ] Cloud Run services use least-privilege service accounts
- [ ] Consider enabling Cloud Armor for DDoS protection
- [ ] Set up Cloud Monitoring alerts for errors

---

## Rollback Plan

If deployment fails or has issues:

```bash
# Rollback backend to previous revision
gcloud run services update-traffic medster-backend \
  --region us-central1 \
  --to-revisions PREVIOUS_REVISION=100

# Rollback frontend to previous revision
gcloud run services update-traffic medster-frontend \
  --region us-central1 \
  --to-revisions PREVIOUS_REVISION=100
```

---

## Summary

✅ **CORS**: Updated to support production URLs  
✅ **Secrets**: Documented all required environment variables  
✅ **Data Strategy**: Recommended Docker image approach for initial deployment  
✅ **Deployment Commands**: Complete step-by-step guide  
✅ **Monitoring**: Log viewing and scaling configuration  

**You are ready to deploy to Google Cloud Run!** 🚀

**Estimated Deployment Time**: 15-20 minutes (including Docker build with 9GB data)
