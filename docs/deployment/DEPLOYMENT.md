# Production Deployment Checklist for Medster

## Pre-Deployment Requirements

### 1. CORS Configuration
**File:** `src/medster/api.py`

Update `allow_origins` to include production URLs:
```python
allow_origins=[
    "http://localhost:3000",  # Development
    "https://medster-frontend-<hash>.run.app",  # Production Cloud Run
    "https://yourdomain.com"  # Custom domain (if applicable)
]
```

### 2. Environment Variables

**Backend (Cloud Run - medster-backend):**
```bash
ANTHROPIC_API_KEY=<production-anthropic-key>
MCP_SERVER_URL=<production-mcp-url>
COHERENT_DATA_PATH=/app/coherent_data/fhir
```

**Frontend (Cloud Run - medster-frontend):**
```bash
NEXTAUTH_URL=https://medster-frontend-<hash>.run.app
NEXTAUTH_SECRET=<strong-random-secret-min-32-chars>
NEXT_PUBLIC_API_URL=https://medster-backend-<hash>.run.app
```

### 3. Coherent Data Storage

**Option A: Include in Docker Image**
- Pros: Simple, self-contained
- Cons: 9GB image size, slow builds
- Best for: Testing/staging

**Option B: Cloud Storage Bucket**
- Pros: Lightweight images, faster deployments
- Cons: Requires bucket setup, mount configuration
- Best for: Production

**Recommended:** Use Cloud Storage with volume mount

### 4. Authentication Setup

Configure NextAuth providers in `frontend/src/app/api/auth/[...nextauth]/route.ts`

## Deployment Steps

### 1. Deploy to Google Cloud Run

```bash
# Set your GCP project
gcloud config set project YOUR_PROJECT_ID

# Submit build
gcloud builds submit --config cloudbuild.yaml

# Get service URLs
gcloud run services describe medster-backend --region us-central1 --format 'value(status.url)'
gcloud run services describe medster-frontend --region us-central1 --format 'value(status.url)'
```

### 2. Configure Environment Secrets

```bash
# Backend secrets
gcloud run services update medster-backend \
  --region us-central1 \
  --update-env-vars ANTHROPIC_API_KEY=<key>

# Frontend secrets
gcloud run services update medster-frontend \
  --region us-central1 \
  --update-env-vars NEXTAUTH_SECRET=<secret>,NEXT_PUBLIC_API_URL=<backend-url>
```

### 3. Update CORS

1. Get frontend URL from step 1
2. Update `src/medster/api.py` with production URL
3. Redeploy backend

### 4. Test Production

1. Access frontend URL
2. Login via NextAuth
3. Test chat: "Get demographics for patient 123"
4. Verify Claude Sonnet 4.5 responses
5. Check Cloud Run logs for errors

## Monitoring

- **Cloud Run Logs:** Monitor for errors and performance
- **API Usage:** Track Anthropic API usage and costs
- **User Analytics:** Monitor authentication and chat usage

## Paywall Integration (Future)

For subscription-based access:
1. Integrate Stripe/payment provider
2. Add subscription tiers to database
3. Implement middleware to check subscription status
4. Gate `/chat` endpoint based on user tier
