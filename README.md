MVP AI Starter
==============

This archive contains a minimal skeleton for the MVP:
- server: Node.js + Express + Bull (Redis) queue. Placeholder image provider.
- client: Minimal React Native (Expo) App.js demo.

Quick start (server):
1. Install dependencies:
   cd server
   npm install
2. Start Redis:
   docker run -p 6379:6379 redis
3. Start server:
   node src/index.js

Notes:
- This is a demo skeleton. Replace in-memory user store with a database and use bcrypt for passwords.
- Replace imageProvider placeholder with real provider (Replicate / Stability / OpenAI) and configure API keys.
- Integrate Stripe for VIP subscriptions (server/.env.example contains keys placeholders).
