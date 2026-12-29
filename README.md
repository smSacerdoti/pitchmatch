# PitchMatch

A full-stack marketplace connecting sports venue owners with players. Venue owners can list open hours and fill empty slots, while players can browse nearby games, join, and pay directly through an internal wallet system.

## Features

**Role-Based Access Control (RBAC)**
- **Player (`player`):** Search games by city, time, and skill level, join matches using their personal wallet, enter an automatic waitlist when full, and track their ELO rating over time.
- **Venue Owner (`venue_owner`):** Manage venues, publish available match slots, track signups, and monitor net revenue after platform fees.
- **Admin (`admin`):** Approve new venues, configure the platform commission rate, and view revenue and analytics charts (`Recharts`).

**Wallets & Payments**
- When a match is completed, funds are automatically split between the venue owner's payout and the platform fee.
- Balance updates use atomic MongoDB operations (`$inc`) to prevent race conditions and negative balances.
- Each match has a minimum player threshold (`minPlayers`). If it is not met in time, the match cancels automatically and all players are refunded.

**Security**
- Stateless authentication and authorization using JWT.
- One-way password hashing with Bcrypt.

## Tech Stack
- **Frontend:** React, Vite, CSS3, Recharts, SweetAlert2
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas, Mongoose
- **Auth & Config:** JWT, Bcryptjs, Dotenv

## Local Setup
1. שכפול הפרויקט:

```bash
git clone https://github.com/smSacerdoti/pitchmatch.git
cd pitchmatch
```