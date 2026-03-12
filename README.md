# Maritime Vessel Identity - Backend API

FastAPI backend service for maritime vessel identity resolution system.

## Local Development

### 1. Setup Python environment
```bash
# Create virtual environment
python -m venv venv

# Activate it
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Setup environment variables
```bash
# Copy example file
cp .env.example .env

# Edit .env with your values (Neo4j URI, OpenAI key, etc.)
```

### 4. Copy src folder
```bash
# You need the src/ folder from the main project
# Copy maritime_vessel_system/src/ to this repo as src/
# Structure should be:
# maritime-vessel-backend/
#   ├── index.py
#   ├── src/
#   │   ├── api/
#   │   ├── agents/
#   │   ├── knowledge_graph/
#   │   └── ... (other source files)
#   ├── requirements.txt
```

### 5. Run locally
```bash
# Run with uvicorn
uvicorn index:app --reload --port 8000

# Or test with Python directly
python -c "from index import app; import uvicorn; uvicorn.run(app, host='0.0.0.0', port=8000)"
```

### 6. Test endpoints
```bash
# Health check
curl http://localhost:8000/api/status

# API is now available at http://localhost:8000
```

## Deployment to Vercel

1. Create GitHub repo: `maritime-vessel-backend`
2. Push this folder code to that repo
3. Connect to Vercel (New Project → GitHub)
4. Set environment variables in Vercel Project Settings:
   - `NEO4J_URI`
   - `NEO4J_USERNAME`
   - `NEO4J_PASSWORD`
   - `OPENAI_API_KEY` (optional)
5. Deploy!

## API Endpoints

- `GET /api/status` - Health check
- `GET /api/vessels` - List vessels
- `POST /api/upload` - Upload CSV file
- `POST /api/query` - Execute query with agents
- `GET /api/graph` - Graph data

See main README for full API documentation.
