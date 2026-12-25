<div align="center">

# Rentora

**One place for tenants, landlords and maintenance staff to find homes, book amenities, fix problems and talk.**

[**Open the live app**](https://rentora231.netlify.app/) &nbsp;·&nbsp; [Technical reference](docs/REFERENCE.md) &nbsp;·&nbsp; [Run it locally](#run-it-locally)

![React 19](https://img.shields.io/badge/React_19-20232a?logo=react) ![Express 5](https://img.shields.io/badge/Express_5-000?logo=express) ![MongoDB](https://img.shields.io/badge/MongoDB-13aa52?logo=mongodb&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-d82c20?logo=redis&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socketdotio)

<img src="docs/screenshots/landing.png" width="900" alt="Rentora landing page" />

</div>

## The problem

In many rented homes, repairs are chased over phone calls, shared facilities are booked on paper, and nobody can see how long a complaint has been open. Rentora puts all of it in one app, and each person sees only what their role needs.

## See it

| Landlord dashboard | Browse properties |
|:---:|:---:|
| ![Landlord dashboard with open requests and completion rate](docs/screenshots/dashboard.png) | ![Property listing with search and filters](docs/screenshots/properties.png) |
| **Maintenance board** | **My bookings** |
| ![Maintenance requests grouped by pending, in progress and resolved](docs/screenshots/maintenance.png) | ![Upcoming property and amenity bookings](docs/screenshots/bookings.png) |

<sub>Captured from the app running locally with generated sample data. Property photos are placeholders.</sub>

## What it does

| Who | What they can do |
|:---|:---|
| **Tenant** | Find a property, request to join it, book it or its amenities, report a problem and rate the repair |
| **Landlord** | List properties, approve tenants and bookings, assign staff to repairs |
| **Maintenance staff** | See assigned requests and update their status |
| **Admin** | Approve role requests and follow repair performance across the platform |

Everyone also gets live chat and notifications.

## Engineering highlights

- **Bookings are checked inside a database transaction.** Before a slot is saved, the server checks opening hours, whether the user already has a clashing booking, and whether the amenity is full.
  [`bookingController.js`](backend/src/controllers/bookingController.js)
- **Rate limiting built by hand on Redis.** A sliding window on a sorted set protects sign-in, OTP and token routes. If Redis is down, those routes refuse requests rather than run unprotected.
  [`rateLimiter.js`](backend/src/middleware/rateLimiter.js)
- **Logging out really logs you out.** Tokens live in `HttpOnly` cookies and are added to a Redis blocklist on logout until they would have expired.
  [`authService.js`](backend/src/services/authService.js)
- **Repairs are measured.** The maintenance API works out average resolution time and compares it with a 48-hour target.
  [`maintenanceController.js`](backend/src/controllers/maintenanceController.js)
- **Real-time chat.** Each user joins their own Socket.IO room, and messages are stored in MongoDB before they are delivered.
  [`socketHandler.js`](backend/src/socket/socketHandler.js)

```mermaid
flowchart LR
    U[React app] -->|REST + cookies| L[Redis rate limiter]
    L --> A[Express API]
    U <-->|chat, notifications| S[Socket.IO]
    A --> M[(MongoDB)]
    S --> M
    A --> R[(Redis: limits, blocklist, cache)]
    A --> C[Cloudinary images]
    A --> E[Email OTP]
```

## Run it locally

You need Node.js 20.19 or newer, MongoDB and Redis. Creating bookings uses transactions, so MongoDB must run as a replica set (MongoDB Atlas already does).

```bash
git clone https://github.com/nitin-code6/rentora.git
cd rentora
```

**1. API.** Create `backend/.env`:

```env
PORT=5000
DB_CONNECT_STRING=mongodb://127.0.0.1:27017/rentora
JWT_ACCESS_SECRET=change_me
JWT_REFRESH_SECRET=change_me_too
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASS=your_redis_password
CLIENT_ORIGIN=http://localhost:5173
```

```bash
cd backend
npm install
npm run dev
```

**2. Web app.** Create `frontend/.env`. The API address has no `/api` at the end:

```env
VITE_API_BASE_URL=http://localhost:5000
VITE_SOCKET_URL=http://localhost:5000
```

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. Email OTP, Google sign-in and image upload need their own keys; every setting is listed in the [technical reference](docs/REFERENCE.md#backend-env-reference).

## Next

- Commit the automated test suite to this repository
- Repeat the load tests, with rate limiting accounted for, and publish the results
- Online rent payment

## Author

**Nitin Kumar** · [GitHub](https://github.com/nitin-code6) · [LinkedIn](https://linkedin.com/in/nitbit07) · [Email](mailto:nitbit710@gmail.com)

Built during the Unified Mentor internship. Released under the [ISC License](LICENSE).
