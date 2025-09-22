# Courier Tracking API (Simple)

This is a simple courier-tracking API built with Node.js, Express and MongoDB. It provides endpoints to create parcels, update status, and track by tracking ID.

## Features
- Create parcel (admin)
- Track parcel by trackingId (public)
- Update parcel status (admin)
- List parcels (admin)

## Quick setup
1. Install Node.js (v18+ recommended)
2. Copy `.env.example` -> `.env` and fill values (MONGODB_URI, API_KEY)
3. `npm install`
4. `npm run dev` (or `npm start`)

## Example requests

### Create parcel (Admin)
POST /api/parcels
Headers: x-api-key: YOUR_API_KEY
Body (JSON):
```
{
  "senderName": "Ali",
  "receiverName": "Ahmed",
  "origin": "Karachi",
  "destination": "Lahore"
}
```

### Track (Public)
GET /api/track/CTABC1234

### Update status (Admin)
PATCH /api/parcels/CTABC1234
Headers: x-api-key: YOUR_API_KEY
Body:
```
{
  "status": "In Transit",
  "location": "Lahore Hub"
}
```

## Deploy
You can deploy to Render, Railway, Fly.io, or any Node-friendly host. For MongoDB, use MongoDB Atlas (free tier).
