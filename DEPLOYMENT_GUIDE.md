# Deployment Guide - Fateh Results Advisory Cold Caller App

## Timeline: 6-Day Sprint (May 5-11)

### Day 1-2: Setup & Infrastructure
- [x] Create GitHub repository
- [x] Build React frontend
- [x] Build Node.js backend
- [x] Design Supabase database
- [ ] Setup Supabase project

### Day 3-4: Frontend & Backend
- [ ] Test authentication
- [ ] Test API endpoints
- [ ] Deploy to Vercel (staging)

### Day 5: Testing & Polish
- [ ] User acceptance testing
- [ ] Bug fixes
- [ ] Performance optimization

### Day 6: Production Deploy
- [ ] Deploy to production
- [ ] Seed test data
- [ ] Launch with Jaspreet

---

## Step-by-Step Deployment

### 1. Supabase Setup (15 minutes)

1. Go to supabase.com and create account
2. Create new project
3. Go to SQL Editor
4. Paste content from `supabase/migrations/001_init.sql`
5. Execute SQL
6. Go to Project Settings → API → Copy:
   - Project URL
   - anon public key

### 2. Vercel Setup - Frontend (10 minutes)

1. Go to vercel.com
2. Click "Add New..." → "Project"
3. Import repository (GitHub)
4. Set build settings:
   - Framework: Vite
   - Root Directory: `frontend`
   - Build command: `npm run build`
   - Output Directory: `dist`
5. Set Environment Variables:
   - `VITE_API_URL=https://your-backend-url.com`
6. Deploy

### 3. Backend Deployment (Choose One)

#### Option A: Railway.app (Recommended - Easiest)

1. Go to railway.app
2. Create account with GitHub
3. Create new project
4. Deploy code
5. Set environment variables:
   - `PORT=3001`
   - `SUPABASE_URL=<from supabase>`
   - `SUPABASE_KEY=<from supabase>`
   - `JWT_SECRET=<generate random string>`
6. Get Railway URL
7. Update Vercel `VITE_API_URL` with Railway URL

#### Option B: AWS Lambda (Advanced)

See AWS Lambda deployment docs

#### Option C: Digital Ocean (Moderate)

1. Create droplet
2. SSH in
3. Install Node.js
4. Clone repository
5. Setup environment variables
6. Run `npm install` and `npm run build`
7. Use PM2 or systemd to keep running

### 4. Database Connection String (Supabase)

Copy from Supabase Project Settings → API:

```
postgresql://postgres:[password]@[host]:5432/postgres
```

### 5. Final Environment Variables

**Backend (.env)**:
```
PORT=3001
SUPABASE_URL=https://xxxxx.supabase.co
SUPABASE_KEY=eyJxxx...
JWT_SECRET=your-random-secret-key
NODE_ENV=production
```

**Frontend (.env.production)**:
```
VITE_API_URL=https://your-backend-domain.com
```

### 6. Test Everything

```bash
# Test health endpoint
curl https://your-backend.com/api/health

# Test auth
curl -X POST https://your-backend.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password"}'

# Test frontend
Open frontend in browser
```

### 7. Add Test Data

```bash
# Create seed script or use Supabase UI
# Add 10 test prospects
# Create 2-3 test callers
```

### 8. Go Live!

1. Invite Jaspreet to callers dashboard
2. Add her prospects
3. Monitor logs
4. Be ready for support

---

## Troubleshooting

### Database connection error
- Verify Supabase URL and key
- Check IP whitelist (Supabase settings)
- Ensure migrations ran successfully

### CORS errors
- Check backend CORS settings
- Verify frontend URL is whitelisted
- Check API response headers

### Auth not working
- Verify JWT_SECRET matches between frontend and backend
- Check token is being sent in headers
- Verify Supabase users table has data

### Real-time updates not working
- Check WebSocket connection
- Verify Supabase real-time subscriptions enabled
- Check browser console for errors

---

## Monitoring

### Check logs:
- Vercel: Dashboard → Deployments → Logs
- Railway: Dashboard → Logs
- Supabase: Project → Logs

### Monitor performance:
- Vercel Analytics
- Supabase Dashboard

---

## Rollback Plan

If something breaks:

1. **Frontend**: Revert on Vercel (1 click)
2. **Backend**: Rollback on Railway/hosting provider
3. **Database**: Keep backups in Supabase

---

**Timeline**: Complete by May 11 evening ✓
