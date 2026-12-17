# Digital Psychometric Assessment System — Public Deployment Guide

**Architecture:**
- **Frontend:** React + TypeScript + Vite → **Vercel** (`vercel.json` SPA rewrites)
- **Backend:** Python + Flask + Gunicorn → **Render** (`render.yaml`, `backend/run.py`)
- **Database:** Managed Cloud **MySQL** (e.g., Aiven, Railway, DigitalOcean, or AWS RDS)

---

## 1. Managed Cloud MySQL Database Setup

1. Provision a MySQL 8.x instance in your cloud provider and create a database named `digital_psychometric_db`.
2. Note your connection string in SQLAlchemy + PyMySQL format (never commit credentials):
   ```env
   DATABASE_URL=mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<DB_HOST>:<DB_PORT>/digital_psychometric_db
   ```
   *(If your managed MySQL requires SSL, append `?ssl_verify_cert=true` or provider SSL parameters to `DATABASE_URL`.)*

---

## 2. Backend Deployment (Render)

1. Push your repository to GitHub/GitLab (ensure `.env` and `backend/psychometric.db` are **not** committed).
2. In Render, create a **New Web Service** (or Blueprint using `render.yaml`) with:
   - **Root Directory:** `backend`
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn -w 2 -b 0.0.0.0:$PORT run:app`
   - **Health Check Path:** `/health`
3. Set these **Render Environment Variables**:
   ```env
   SECRET_KEY=<generate-a-64-char-random-secret>
   DATABASE_URL=mysql+pymysql://<DB_USER>:<DB_PASSWORD>@<DB_HOST>:<DB_PORT>/digital_psychometric_db
   PUBLIC_APP_URL=https://YOUR-VERCEL-DOMAIN.vercel.app
   CORS_ALLOWED_ORIGINS=https://YOUR-VERCEL-DOMAIN.vercel.app
   SESSION_COOKIE_SECURE=true
   SESSION_COOKIE_SAMESITE=None
   ```
4. After the first deploy, open the **Render Shell** and seed the official 50-question assessment + configure your Project Owner Admin account:
   ```bash
   export FLASK_APP=run.py
   flask seed
   flask configure-owner-admin
   ```

### Local Backend Test Commands
```bash
cd /home/perumal/Desktop/NITTTR/backend
source .venv/bin/activate
pip install -r requirements.txt
python run.py
# Verify health endpoint:
curl -i http://127.0.0.1:5001/health
```

---

## 3. Frontend Deployment (Vercel)

```bash
cd /home/perumal/Desktop/NITTTR
npm install
npm run build
npm install -g vercel
vercel
```

In the **Vercel Dashboard → Project Settings → Environment Variables** (for Production & Preview), add:
```env
VITE_API_BASE_URL=https://YOUR-RENDER-BACKEND.onrender.com
VITE_PUBLIC_APP_URL=https://YOUR-VERCEL-DOMAIN.vercel.app
```

Then deploy to production:
```bash
vercel --prod
```

*(After Vercel gives you the final production HTTPS URL, ensure `PUBLIC_APP_URL` and `CORS_ALLOWED_ORIGINS` on Render match that exact `https://...` URL with no trailing slash.)*

---

## 4. Database Backup

```bash
mysqldump -h <DB_HOST> -P <DB_PORT> -u <DB_USER> -p digital_psychometric_db > backup_$(date +%F).sql
```
