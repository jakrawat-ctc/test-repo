# PostgreSQL API with Python

API for managing data in PostgreSQL Database using FastAPI

## Features

- **POST /items** - Create new data (PUSH)
- **GET /items** - Retrieve all data
- **GET /items/{id}** - Retrieve data by ID
- **DELETE /items/{id}** - Delete data by ID

## Installation

1. **Check if Python is installed:**
```bash
python --version
```

2. Install dependencies:
```bash
# For Windows (recommended)
python -m pip install -r requirements.txt

# or
pip install -r requirements.txt
```

**Note:** If `pip` is not recognized, use `python -m pip` instead (see SETUP_GUIDE.md for more details)

2. **Install and configure PostgreSQL:**
   - See details in `POSTGRESQL_SETUP.md`
   - Start PostgreSQL service:
     ```powershell
     .\start-postgres.ps1
     ```
   - or check status:
     ```powershell
     .\check-postgres.ps1
     ```

3. Create `.env` file and set DATABASE_URL:
```
DATABASE_URL=postgresql://username:password@localhost:5432/database_name
```

**Example:**
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/mydb
```

## Running

### 1. Start PostgreSQL Database:
```powershell
.\start-postgres.ps1
```

### 2. Run API Server:
```bash
# For Windows (recommended)
python -m uvicorn main:app --reload

# or
uvicorn main:app --reload
```

API will run at: http://localhost:8000

### Additional Scripts:
- `.\start-postgres.ps1` - Start PostgreSQL service
- `.\stop-postgres.ps1` - Stop PostgreSQL service
- `.\check-postgres.ps1` - Check PostgreSQL status

## API Documentation

After running the server, you can access the API documentation at:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Usage Examples

### Create new data (POST)
```bash
curl -X POST "http://localhost:8000/items" \
  -H "Content-Type: application/json" \
  -d '{"name": "Test", "description": "Description"}'
```

### Retrieve all data (GET)
```bash
curl "http://localhost:8000/items"
```

### Retrieve data by ID (GET)
```bash
curl "http://localhost:8000/items/1"
```

### Delete data (DELETE)
```bash
curl -X DELETE "http://localhost:8000/items/1"
```

## Project Structure

```
.
├── main.py               # FastAPI application and endpoints
├── database.py           # Database configuration
├── models.py             # SQLAlchemy models
├── schemas.py            # Pydantic schemas
├── requirements.txt      # Dependencies
├── start-postgres.ps1    # Script to start PostgreSQL
├── stop-postgres.ps1     # Script to stop PostgreSQL
├── check-postgres.ps1    # Script to check PostgreSQL status
├── README.md             # Documentation
├── SETUP_GUIDE.md        # Installation and troubleshooting guide
└── POSTGRESQL_SETUP.md   # PostgreSQL installation and setup guide
```
