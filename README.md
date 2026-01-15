# PostgreSQL API with Python

API สำหรับการจัดการข้อมูลใน PostgreSQL Database โดยใช้ FastAPI

## คุณสมบัติ

- **POST /items** - สร้างข้อมูลใหม่ (PUSH)
- **GET /items** - ดึงข้อมูลทั้งหมด
- **GET /items/{id}** - ดึงข้อมูลตาม ID
- **DELETE /items/{id}** - ลบข้อมูลตาม ID

## การติดตั้ง

1. **ตรวจสอบว่า Python ติดตั้งแล้ว:**
```bash
python --version
```

2. ติดตั้ง dependencies:
```bash
# สำหรับ Windows (แนะนำ)
python -m pip install -r requirements.txt

# หรือ
pip install -r requirements.txt
```

**หมายเหตุ:** ถ้า `pip` ไม่ถูก recognize ให้ใช้ `python -m pip` แทน (ดู SETUP_GUIDE.md สำหรับรายละเอียดเพิ่มเติม)

2. **ติดตั้งและตั้งค่า PostgreSQL:**
   - ดูรายละเอียดใน `POSTGRESQL_SETUP.md`
   - เริ่มต้น PostgreSQL service:
     ```powershell
     .\start-postgres.ps1
     ```
   - หรือตรวจสอบสถานะ:
     ```powershell
     .\check-postgres.ps1
     ```

3. สร้างไฟล์ `.env` และกำหนดค่า DATABASE_URL:
```
DATABASE_URL=postgresql://username:password@localhost:5432/database_name
```

**ตัวอย่าง:**
```
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/mydb
```

## การรัน

### 1. เริ่มต้น PostgreSQL Database:
```powershell
.\start-postgres.ps1
```

### 2. รัน API Server:
```bash
# สำหรับ Windows (แนะนำ)
python -m uvicorn main:app --reload

# หรือ
uvicorn main:app --reload
```

API จะทำงานที่: http://localhost:8000

### Scripts เพิ่มเติม:
- `.\start-postgres.ps1` - เริ่มต้น PostgreSQL service
- `.\stop-postgres.ps1` - หยุด PostgreSQL service
- `.\check-postgres.ps1` - ตรวจสอบสถานะ PostgreSQL

## API Documentation

เมื่อรัน server แล้ว สามารถเข้าดู API documentation ได้ที่:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## ตัวอย่างการใช้งาน

### สร้างข้อมูลใหม่ (POST)
```bash
curl -X POST "http://localhost:8000/items" \
  -H "Content-Type: application/json" \
  -d '{"name": "ทดสอบ", "description": "รายละเอียด"}'
```

### ดึงข้อมูลทั้งหมด (GET)
```bash
curl "http://localhost:8000/items"
```

### ดึงข้อมูลตาม ID (GET)
```bash
curl "http://localhost:8000/items/1"
```

### ลบข้อมูล (DELETE)
```bash
curl -X DELETE "http://localhost:8000/items/1"
```

## โครงสร้างโปรเจกต์

```
.
├── main.py           # FastAPI application และ endpoints
├── database.py       # Database configuration
├── models.py         # SQLAlchemy models
├── schemas.py        # Pydantic schemas
├── main.py               # FastAPI application และ endpoints
├── database.py           # Database configuration
├── models.py             # SQLAlchemy models
├── schemas.py            # Pydantic schemas
├── requirements.txt      # Dependencies
├── start-postgres.ps1    # Script สำหรับ start PostgreSQL
├── stop-postgres.ps1     # Script สำหรับ stop PostgreSQL
├── check-postgres.ps1    # Script สำหรับตรวจสอบสถานะ PostgreSQL
├── README.md             # Documentation
├── SETUP_GUIDE.md        # คู่มือการติดตั้งและแก้ไขปัญหา
└── POSTGRESQL_SETUP.md   # คู่มือการติดตั้งและตั้งค่า PostgreSQL
```
