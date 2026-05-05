# Fateh Results Advisory - Cold Caller Command Center

A professional cold calling management and commission tracking application built with React, Node.js, and Supabase.

## Features

- **Caller Dashboard**: Real-time call tracking, prospect queue, and quick logging
- **Admin Dashboard**: Manage prospects, monitor leaderboard, track performance
- **Real-time Leaderboard**: Live rankings of all callers
- **Commission Tracking**: Automatic commission calculation ($150 at $200 threshold)
- **2% Royalty Tracking**: Monthly royalty calculations
- **Statistics & Analytics**: Daily, weekly, monthly, and all-time stats
- **Mobile Responsive**: Works on all devices
- **WebSocket Real-time Updates**: Live data synchronization

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Recharts
- **Backend**: Node.js, Express, TypeScript
- **Database**: Supabase (PostgreSQL)
- **Hosting**: Vercel (Frontend) + Supabase (Database)
- **Real-time**: WebSockets

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- Supabase account (free at supabase.com)
- Vercel account (free at vercel.com)

### Installation

1. Clone the repository
```bash
git clone https://github.com/fatehwork05/fateh-results-coldcaller-app.git
cd fateh-results-coldcaller-app
```

2. Set up Supabase
```bash
# Create new project at supabase.com
# Copy Supabase URL and API Key
# Create database migrations (see supabase/migrations/001_init.sql)
```

3. Set up frontend
```bash
cd frontend
npm install
cp .env.example .env.local
# Update VITE_API_URL if needed
```

4. Set up backend
```bash
cd ../backend
npm install
cp .env.example .env
# Add your Supabase credentials and JWT secret
```

### Running Locally

**Terminal 1 - Backend**:
```bash
cd backend
npm run dev
# Server runs on http://localhost:3001
```

**Terminal 2 - Frontend**:
```bash
cd frontend
npm run dev
# App runs on http://localhost:5173
```

### Deployment

#### Deploy to Vercel (Frontend)

1. Push code to GitHub
2. Go to vercel.com and import project
3. Set environment variables
4. Deploy

#### Deploy Backend

Options:
- Railway.app (easy setup, ~$5/mo)
- AWS Lambda + API Gateway
- Heroku (free tier deprecated)
- Digital Ocean App Platform

#### Supabase Database

- Create project at supabase.com
- Run migrations
- Copy connection strings to environment variables

## API Endpoints

### Auth
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Calls
- `POST /api/calls/log` - Log a call
- `GET /api/calls` - Get caller's calls

### Prospects
- `GET /api/prospects` - Get assigned prospects
- `POST /api/prospects/upload` - Upload prospects (CSV)

### Stats
- `GET /api/stats` - Get caller statistics

### Leaderboard
- `GET /api/leaderboard` - Get leaderboard rankings

## Commission Structure

- **Base Commission**: $150 when prospect pays $200+
- **Royalty**: 2% of all future invoices from that prospect
- **Bonus Milestones**:
  - 10 clients: $500
  - 50 clients: $2,500
  - 100 clients: $5,000
  - 200 clients: $10,000

## Database Schema

See `supabase/migrations/001_init.sql` for full schema.

Tables:
- users
- callers
- prospects
- call_logs
- commissions
- daily_stats

## Environment Variables

### Frontend (.env.local)
```
VITE_API_URL=http://localhost:3001
```

### Backend (.env)
```
PORT=3001
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
JWT_SECRET=your_jwt_secret
NODE_ENV=development
```

## Development

### Project Structure
```
fateh-results-coldcaller-app/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── types/
│   │   └── App.tsx
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── middleware/
│   │   └── server.ts
│   └── package.json
└── supabase/
    └── migrations/
```

## License

© 2026 Fateh Results Advisory. All rights reserved.
