# 🚀 Quick Start Deployment Guide

**Target**: Deploy by May 11 (6 days)

## Phase 1: Local Testing (Today - Day 1)

### 1. Start Backend
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your values:
# SUPABASE_URL, SUPABASE_KEY, JWT_SECRET
npm run dev
```

Verify: http://localhost:3001/api/health

### 2. Start Frontend
```bash
cd frontend
npm install
npm run dev
```

Verify: http://localhost:5173

### 3. Test Authentication
- Register: test@example.com / password123
- Login: same credentials
- Should see Dashboard

---

## Phase 2: Database Setup (Day 2)

### 1. Create Supabase Project
- Go to supabase.com
- Create account
- New project
- Copy URL and API key
- Save to .env files

### 2. Run Migrations
```bash
# In Supabase UI:
# SQL Editor → New Query
# Paste content from: supabase/migrations/001_init.sql
# Execute
```

### 3. Create Test Data
```sql
-- In Supabase SQL Editor, create test users:
INSERT INTO users (email, name, password_hash, role) VALUES
('jaspreet@example.com', 'Jaspreet Kaur', 'hashed_pwd', 'caller'),
('fateh@example.com', 'Fateh Singh', 'hashed_pwd', 'admin');

-- Create test prospects:
INSERT INTO prospects (company_name, contact_email, contact_phone, service_type) VALUES
('Dalton Trucking', 'ops@dalton.ca', '604-555-0101', 'Fleet'),
('AllCargo Express', 'info@allcargo.ca', '604-555-0102', 'Fleet'),
-- ... more prospects
```

---

## Phase 3: Deploy Frontend (Day 3-4)

### 1. Push Code to GitHub
```bash
git add .
git commit -m "Initial Cold Caller App"
git push origin main
```

### 2. Deploy to Vercel
1. Go to vercel.com
2. "Import Project" from GitHub
3. Select: `fateh-results-coldcaller-app`
4. Configure:
   - Framework: Vite
   - Root: `frontend`
   - Build: `npm run build`
5. Environment Variables:
   - `VITE_API_URL=http://localhost:3001` (for now)
6. Deploy

Get Vercel URL: `https://your-project.vercel.app`

---

## Phase 4: Deploy Backend (Day 4-5)

### Option: Railway.app (Easiest)

1. Go to railway.app
2. "New Project"
3. "Deploy from GitHub"
4. Select your repository
5. Configure:
   - Root directory: `backend`
   - Build command: `npm install && npm run build`
   - Start command: `npm start`
6. Environment Variables:
   ```
   PORT=3001
   SUPABASE_URL=your-supabase-url
   SUPABASE_KEY=your-supabase-key
   JWT_SECRET=generate-random-string
   NODE_ENV=production
   ```
7. Deploy

Get Railway URL: `https://your-backend.railway.app`

### Update Frontend
- Go back to Vercel
- Settings → Environment Variables
- Update `VITE_API_URL=https://your-backend.railway.app`
- Redeploy

---

## Phase 5: Testing (Day 5)

Test endpoints:
```bash
# Health
curl https://your-backend.railway.app/api/health

# Register
curl -X POST https://your-backend.railway.app/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","name":"Test","password":"password123"}'

# Login
curl -X POST https://your-backend.railway.app/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'

# Get Prospects
curl https://your-backend.railway.app/api/prospects \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Test Frontend:
- Open Vercel URL
- Register
- Login
- Check dashboard loads

---

## Phase 6: Go Live (Day 6)

### 1. Add Real Data
- Populate prospects from CSV
- Create Jaspreet as caller
- Create yourself as admin

### 2. Final Tests
- Caller can log calls
- Admin can see leaderboard
- Real-time updates work
- Mobile view works

### 3. Launch
- Share URL with Jaspreet
- Monitor logs
- Be ready for support

---

## 🎯 Checklist

**Setup:**
- [ ] Supabase project created
- [ ] Database migrations run
- [ ] .env files configured

**Local:**
- [ ] Backend runs locally
- [ ] Frontend runs locally
- [ ] Can login/register
- [ ] Can access dashboard

**Deployed:**
- [ ] Code pushed to GitHub
- [ ] Frontend on Vercel
- [ ] Backend on Railway
- [ ] Environment variables set
- [ ] Domains accessible

**Testing:**
- [ ] Auth works
- [ ] API endpoints work
- [ ] Database connected
- [ ] Real-time updates work
- [ ] Mobile responsive

**Live:**
- [ ] Data seeded
- [ ] Jaspreet invited
- [ ] Dashboard working
- [ ] Ready for callers

---

## Commands Reference

```bash
# Backend
cd backend
npm install
npm run dev                    # Local dev
npm run build && npm start    # Production

# Frontend
cd frontend
npm install
npm run dev                    # Local dev
npm run build                  # Build for production

# Push to GitHub
git add .
git commit -m "message"
git push origin main
```

---

**You've got this! 🚀 Deploy by May 11!**
