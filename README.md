# Project

## 구조

```
├── backend/          # FastAPI 백엔드
│   ├── app/
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/         # React + Vite 프론트엔드
│   ├── src/
│   ├── Dockerfile
│   └── package.json
└── README.md
```

## 로컬 개발

```bash
# 백엔드
cd backend && pip install -r requirements.txt && uvicorn app.main:app --reload

# 프론트엔드
cd frontend && npm install && npm run dev
```
