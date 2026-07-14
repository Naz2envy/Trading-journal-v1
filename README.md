# TradeLens Journal

A private, Apple-inspired AI trading journal built with Next.js, TypeScript, Recharts and the OpenAI Responses API.

## Features
- Light and dark modes
- Dashboard KPIs, equity curve and direction split
- Searchable journal
- Trade detail review
- Analytics by setup, session and emotion
- P&L calendar
- Personal AI coach insights
- Screenshot upload and AI extraction route
- Automatic R-multiple and P&L calculation
- Local browser persistence
- Responsive desktop/mobile layout

## Run locally
```bash
npm install
cp .env.example .env.local
npm run dev
```
Open http://localhost:3000.

## Enable screenshot AI
Add your API key to `.env.local`:
```env
OPENAI_API_KEY=your_key_here
OPENAI_VISION_MODEL=gpt-4.1-mini
```
Without a key, screenshot upload returns safe demo data so the workflow can still be tested.

## Deploy
Push the folder to GitHub, import it into Vercel, then add the two environment variables in Vercel project settings.

## Current storage
The MVP stores trades in browser localStorage. For multi-device sync, replace this with Supabase using the included Trade type as the database schema.
