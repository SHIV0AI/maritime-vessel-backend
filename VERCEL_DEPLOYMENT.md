# Vercel Deployment Guide - CSV File Handling

## Problem
When deploying to Vercel with separate containers (frontend and backend), the CSV file path resolution fails because:
- Frontend container (Vercel): `/frontend/` or isolated environment
- Backend container (separate): `/backend/`, `/var/task/`, or other paths
- CSV files aren't automatically accessible at their local dev paths

## Solutions

### Option 1: Use CSV_FILE_PATH Environment Variable (Recommended)

1. **Set the environment variable in Vercel:**
   - Go to your Vercel backend project settings
   - Add environment variable: `CSV_FILE_PATH=/path/to/case_study_dataset_202509152039.csv`
   - Common paths for Vercel serverless:
     - `/var/task/case_study_dataset_202509152039.csv`
     - `/var/task/api/case_study_dataset_202509152039.csv`
     - `/home/*/code/case_study_dataset_202509152039.csv`

2. **The backend will automatically check this path** via the `/api/load-default` endpoint

### Option 2: Call Configuration Endpoint Dynamically

After deployment, call the `/api/configure-csv` endpoint:

```bash
# Configure CSV path via API
curl -X POST "https://your-backend-url/api/configure-csv?csv_path=/var/task/case_study_dataset_202509152039.csv"

# Response:
{
  "status": "ok",
  "available": true,
  "message": "CSV loaded successfully from /var/task/case_study_dataset_202509152039.csv",
  "records": 10000,
  "columns": ["col1", "col2", ...]
}
```

### Option 3: Upload CSV via Frontend

Use the existing `/api/upload` endpoint from the frontend UI:
- Users can upload CSV file through the web interface
- No path configuration needed, just upload the file

## Debugging

### Check Available CSV Paths
```bash
curl https://your-backend-url/api/csv-paths
```

Response shows:
- Current working directory
- Script directory
- All paths being checked
- Which paths exist
- Environment variable value

### Check System Status
```bash
curl https://your-backend-url/api/status
```

Response shows:
- Dataset loading status
- Record count if loaded
- Validation status
- Graph build status

## Updated Endpoints

### `/api/load-default` (Enhanced)
- Now includes comprehensive path searching
- Adds detailed debug logging
- Checks paths in this order:
  1. Local dev paths (api/, src/, backend/)
  2. Vercel serverless paths (/var/task/)
  3. Environment variable path (CSV_FILE_PATH)
  4. Current working directory

**Response includes:**
```json
{
  "status": "ok",
  "available": true/false,
  "message": "Status message",
  "records": 10000,
  "columns": ["col1", "col2", ...],
  "path": "/path/to/csv",  // Actual path used
  "debug_paths": [...]      // All paths tried (if not found)
}
```

### `/api/configure-csv` (New)
**POST** - Set CSV file path dynamically

**Parameters:**
- `csv_path` (string, required): Full path to CSV file

**Usage:**
```bash
# Via query parameter
POST /api/configure-csv?csv_path=/var/task/my_data.csv

# Via JSON body
POST /api/configure-csv
Content-Type: application/json
{"csv_path": "/var/task/my_data.csv"}
```

### `/api/csv-paths` (New)
**GET** - Debug endpoint showing all paths being checked

**Useful for:**
- Troubleshooting missing CSV files
- Verifying environment variable configuration
- Understanding path resolution in Vercel container

## Deployment Checklist

- [ ] CSV files are included in git repository (tracked)
- [ ] Set `CSV_FILE_PATH` environment variable in Vercel
- [ ] Test `/api/load-default` endpoint after deployment
- [ ] If fails, call `/api/csv-paths` to debug
- [ ] Verify `/api/status` shows dataset loaded
- [ ] Frontend can see data in Knowledge Graph UI

## Frontend Integration

The frontend automatically calls `/api/load-default` on page load via [DashBoard.jsx](../maritime-vessel-frontend/src/components/Dashboard.jsx):

```javascript
useEffect(() => {
  fetch(`${API_URL}/api/load-default`)
    .then(res => res.json())
    .then(data => {
      if (data.available) {
        // CSV loaded successfully
        console.log(`Loaded ${data.records} records`);
      } else {
        // User must upload CSV via UI
        console.log('No default dataset found');
      }
    });
}, []);
```

## File Structure

```
maritime-vessel-backend/
├── case_study_dataset_202509152039.csv  ← Must be deployed
├── src/
│   ├── api/
│   │   ├── case_study_dataset_202509152039.csv  ← Backup copy
│   │   └── app.py
│   └── ...
└── api/
    ├── case_study_dataset_202509152039.csv  ← Backup copy
    └── index.py
```

All copies are tracked in git and deployed to Vercel.
