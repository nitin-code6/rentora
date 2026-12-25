# Rentora: technical reference

Folder structure, architecture, data model, API, socket events and settings. Start with the [README](../Readme.md) for an overview.

## 📁 Folder Structure

```
Rentora/
├── backend/
│   ├── src/
│   │   ├── config/                # Environment & Infrastructure Connections
│   │   │   ├── cloudinary.js      # Cloudinary API Configuration
│   │   │   ├── db.js              # Mongoose MongoDB Connection Handler
│   │   │   ├── env.js             # Centralized Process Environment Schema
│   │   │   ├── nodemailer.js      # SMTP Transport Configuration
│   │   │   ├── redis.js           # Redis v5 Standalone Client Wrapper
│   │   │   └── socket.js          # Socket.IO Gateway Server Setup
│   │   ├── controllers/           # HTTP Request & Business Logic Controllers
│   │   │   ├── amenityController.js       # Amenity CRUD & Operating Hour Logic
│   │   │   ├── authController.js          # Registration, Login, Google OAuth, Refresh & OTP
│   │   │   ├── bookingController.js       # Slot Overlap Validation & Booking Lifecycle
│   │   │   ├── dashboardController.js     # Role-Aware Metric Generation & Notifications
│   │   │   ├── maintenanceController.js   # Ticket Lifecycle, Staff Assign & SLA KPI API
│   │   │   ├── messageController.js       # Chat History & Contact List Retrieval
│   │   │   ├── propertyController.js      # Property Search, Filters, Tenant Applications
│   │   │   └── userController.js          # Role Escalation & Profile Management
│   │   ├── middleware/            # Custom Express Middleware Pipeline
│   │   │   ├── adminMiddleware.js         # Strict Admin Role Authorization Guard
│   │   │   ├── landlordMiddleware.js      # Landlord & Admin Authorization Guard
│   │   │   ├── rateLimiter.js             # Atomic Redis ZSET Sliding Window Rate Limiter
│   │   │   ├── tenantMiddleware.js        # Universal Auth & Blacklist Verification Guard
│   │   │   └── uploadMiddleware.js        # Multer File Interceptor Configuration
│   │   ├── models/                # Mongoose Database Schemas & Models
│   │   │   ├── amenity.js                 # Amenity Collection Schema
│   │   │   ├── booking.js                 # Booking Collection Schema
│   │   │   ├── maintainanceRequest.js     # Maintenance Ticket & Review Schema
│   │   │   ├── message.js                 # Socket Chat Message Schema
│   │   │   ├── notification.js            # User Notification Collection Schema
│   │   │   ├── property.js                # Property Listing Schema
│   │   │   └── user.js                    # User Identity & Role Schema
│   │   ├── routes/                # Express Route Declarations
│   │   │   ├── amenities.js               # /api/amenities Routes
│   │   │   ├── auth.js                    # /api/auth Routes with Rate Limiting
│   │   │   ├── bookings.js                # /api/bookings Routes
│   │   │   ├── dashboard.js               # /api/dashboard Routes
│   │   │   ├── maintenance.js             # /api/maintenance Routes
│   │   │   ├── messages.js                # /api/messages Routes
│   │   │   ├── properties.js              # /api/properties Routes
│   │   │   └── users.js                   # /api/users Routes
│   │   ├── services/              # Shared Service Utilities
│   │   │   └── authService.js             # JWT Generation, Cookie Management & Token Invalidation
│   │   ├── socket/                # Socket.IO Event Handlers
│   │   │   └── socketHandler.js           # Room Connection, Message Relay & Read Receipts
│   │   ├── utilities/             # Helper Utilities
│   │   │   ├── otpService.js              # Redis OTP Generation & Email Dispatch
│   │   │   └── validatorUser.js           # Input Payload Validator Utility
│   │   ├── seed.js                # Database Seeding Script with Mock Data
│   │   └── server.js              # HTTP & Socket Server Entry Point
│   ├── .env                       # Backend Environment Variables
│   └── package.json               # Backend NPM Dependencies & Scripts
├── frontend/
│   ├── src/
│   │   ├── components/            # Shared UI Components & Layouts
│   │   │   ├── GoogleAuth.jsx             # Google OAuth Button Component
│   │   │   ├── Layout.jsx                 # Main Shell with Responsive Sidebar & Top Navigation
│   │   │   └── LeftPanel.jsx              # Navigation Menu Sidebar Link Panel
│   │   ├── constants/             # Application Constants
│   │   ├── hooks/                 # Custom React Hooks
│   │   │   └── useAuth.js                 # User Session Hydration Hook
│   │   ├── pages/                 # Full Page View Components
│   │   │   ├── Admin.jsx                  # System Governance & SLA KPI Command Center
│   │   │   ├── Amenities.jsx              # Amenity Catalog & Booking Modal
│   │   │   ├── Bookings.jsx               # User Booking Manager & Check-In Control
│   │   │   ├── Dashboard.jsx              # Role-Based Analytics & Animated KPI Cards
│   │   │   ├── FindProperties.jsx         # Property Marketplace & Advanced Search
│   │   │   ├── ForgotPassword.jsx         # Password Reset & OTP Submission Flow
│   │   │   ├── Login.jsx                  # User Authentication Screen
│   │   │   ├── Maintenance.jsx            # Maintenance Request Desk & Staff Assignment
│   │   │   ├── Messages.jsx               # Real-Time Chat Workspace
│   │   │   ├── Notifications.jsx          # User Notification Feed
│   │   │   ├── Profile.jsx                # Profile Customization & Picture Upload
│   │   │   ├── Properties.jsx             # Landlord Property Listing Workbench
│   │   │   ├── Register.jsx               # Account Registration Page
│   │   │   ├── Settings.jsx               # Preference Settings Workbench
│   │   │   └── VerifyEmail.jsx            # Account OTP Email Activation Page
│   │   ├── services/              # Frontend API Integration Services
│   │   │   ├── amenityService.js          # Amenity API Wrapper
│   │   │   ├── authService.js             # Authentication API Wrapper
│   │   │   ├── bookingService.js          # Booking API Wrapper
│   │   │   ├── dashboardService.js        # Dashboard API Wrapper
│   │   │   ├── maintenanceService.js      # Maintenance API Wrapper
│   │   │   ├── messageService.js          # Chat API Wrapper
│   │   │   ├── propertyService.js         # Property Management API Wrapper
│   │   │   └── userService.js             # User & Role API Wrapper
│   │   ├── utility/               # Helper Functions
│   │   ├── App.jsx                # Client Route Declarations & Landing Screen
│   │   ├── index.css              # Custom Tailwind CSS v4 Theme Rules
│   │   └── main.jsx               # React DOM Entrypoint
│   ├── .env                       # Frontend Environment File
│   ├── package.json               # Frontend NPM Dependencies & Scripts
│   └── vite.config.js             # Vite Build Settings & Plugins
├── docs/                          # Project Documentation & Assets
│   └── screenshots/               # Application UI Screenshots
├── Readme.md                      # Complete Single Source of Truth README
└── summary.md                     # Post-Implementation Project Log
```

---

## 🏗️ Project Architecture

Rentora follows an enterprise **Layered Service-Oriented Architecture** with decoupling between HTTP Request Handling, Business Logic Processing, In-Memory Caching, Persistent Storage, and Socket Handlers.

```mermaid
graph TD
    Client[📱 React 19 Single Page Application] -->|HTTP REST / Cookies| RateLimiter[🛡️ Redis Sliding Window Limiter]
    Client <-->|WebSocket ws://| SocketServer[⚡ Socket.IO Gateway Server]
    
    RateLimiter --> ExpressApp[⚙️ Express 5 Framework Server]
    
    subgraph Express Middleware Pipeline
        ExpressApp --> AuthGuard[🔐 Dual-Token Auth Middleware]
        AuthGuard --> RoleGuard[👑 RBAC Authorization Guard]
    end
    
    subgraph Controllers & Business Layer
        RoleGuard --> AuthCtrl[Authentication Controller]
        RoleGuard --> PropCtrl[Property Controller]
        RoleGuard --> BookCtrl[Booking Controller]
        RoleGuard --> MaintCtrl[Maintenance & SLA Controller]
        RoleGuard --> DashCtrl[Dashboard & KPI Controller]
    end
    
    subgraph Data & Caching Services
        AuthCtrl & PropCtrl & BookCtrl & MaintCtrl & DashCtrl -->|Query / Cache| Redis[🔴 Redis In-Memory Store]
        AuthCtrl & PropCtrl & BookCtrl & MaintCtrl & DashCtrl -->|Persist Data| MongoDB[(🍃 MongoDB Database)]
        PropCtrl & MaintCtrl -->|Upload Media| Cloudinary[☁️ Cloudinary CDN]
        AuthCtrl -->|Send Email OTP| Nodemailer[📧 Nodemailer SMTP]
    end
    
    SocketServer <-->|Broadcast Events| Client
    SocketServer -->|Audit Messages| MongoDB
```

### Component Layer Architecture

```mermaid
graph LR
    subgraph Frontend Client Architecture
        App[App.jsx Router] --> AuthModule[Auth Context & Interceptor]
        App --> LayoutShell[Layout.jsx Shell]
        LayoutShell --> Pages[Dashboard / Properties / Maintenance / Bookings / Chat]
        Pages --> APIServices[Axios API Client Services]
        Pages --> SocketClient[Socket.IO Client Instance]
    end
```

---

## 🔐 Authentication & Security Flow

Rentora implements an enterprise-grade security strategy combining **Dual-Token Cookie Auth**, **Google OAuth 2.0 Verification**, **Redis Blacklisting**, and **Sliding Window Rate Limiting**.

```mermaid
sequenceDiagram
    autonumber
    actor User as Client Browser
    participant API as Express API Server
    participant Redis as Redis Cache Store
    participant DB as MongoDB Database
    
    User->>API: POST /api/auth/login { email, password }
    API->>Redis: Check Sliding Window Limit (ZSET)
    alt Rate Limit Exceeded (> 50 req/15m)
        Redis-->>User: 429 Too Many Requests (Retry-After)
    else Limit OK
        API->>DB: Query User by Email
        DB-->>API: User Document
        API->>API: Verify Password Hash (Bcrypt)
        API->>API: Generate Access Token (15m) & Refresh Token (7d)
        API-->>User: 200 OK + Set-Cookie (accessToken, refreshToken HttpOnly)
    end

    Note over User, API: Authenticated Request Flow
    User->>API: GET /api/properties (Includes Cookies)
    API->>Redis: Check if Access Token in Blacklist
    alt Token Blacklisted
        Redis-->>User: 401 Unauthorized
    else Token Valid
        API->>DB: Fetch Properties
        DB-->>API: Properties Data
        API-->>User: 200 OK (Properties List)
    end
    
    Note over User, API: Logout Flow
    User->>API: POST /api/auth/logout
    API->>Redis: SET blacklist:accessToken (TTL 15m)
    API->>Redis: SET blacklist:refreshToken (TTL 7d)
    API-->>User: 200 OK + Clear-Cookie
```

---

## 💾 Database Design

Rentora relies on MongoDB for flexible, high-performance NoSQL document storage. Data models enforce strict schema validation, indexes, and virtual fields.

```mermaid
erDiagram
    USER ||--o{ PROPERTY : "owns (landlord)"
    USER ||--o{ PROPERTY : "rents (tenant)"
    USER ||--o{ BOOKING : "creates"
    USER ||--o{ MAINTENANCE_REQUEST : "submits"
    USER ||--o{ MAINTENANCE_REQUEST : "assigned to (staff)"
    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ MESSAGE : "sends/receives"
    
    PROPERTY ||--o{ AMENITY : "contains"
    PROPERTY ||--o{ BOOKING : "has"
    PROPERTY ||--o{ MAINTENANCE_REQUEST : "logs"
    
    AMENITY ||--o{ BOOKING : "reserved in"
    
    USER {
        ObjectId _id PK
        string firstname
        string lastname
        string email UK
        string password
        string googleId UK
        string role "tenant | landlord | admin | maintenance_staff"
        string requestedRole
        string phoneNumber
        string profilePicture
        boolean isVerified
        ObjectId[] myProperties FK
        ObjectId[] myTenants FK
    }
    
    PROPERTY {
        ObjectId _id PK
        string propertyName
        string propertyType "gym | house | villa | swimmingpool | commercial | other"
        string propertyAddress
        string city
        string state
        number pincode
        string country
        ObjectId owner FK
        ObjectId[] tenants FK
        ObjectId[] pendingTenants FK
        string[] images
        string description
        number capacity
        string[] amenities
        number pricePerHour
        string rentType "hourly | monthly"
        number openingHour
        number closingHour
        number securityDeposit
        number ratings
    }
    
    AMENITY {
        ObjectId _id PK
        string name
        string description
        string category
        ObjectId property FK
        number capacity
        number pricePerHour
        number openingHour
        number closingHour
        boolean isActive
        string[] images
        number slotDuration
    }

    BOOKING {
        ObjectId _id PK
        ObjectId user FK
        ObjectId property FK
        ObjectId amenity FK
        date bookingStartTime
        date bookingEndTime
        date checkInTime
        date checkOutTime
        string paymentStatus "pending | paid | failed"
        number totalAmount
        string status "pending | booked | checked_in | completed | cancelled | cancellation_requested"
    }

    MAINTENANCE_REQUEST {
        ObjectId _id PK
        ObjectId user FK
        ObjectId property FK
        string title
        string description
        string category
        string status "pending | assigned | in_progress | resolved | cancelled"
        ObjectId assignedStaff FK
        string[] images
        date resolvedAt
        ObjectId resolvedBy FK
        string resolutionNotes
        string feedback
        number rating
    }

    NOTIFICATION {
        ObjectId _id PK
        ObjectId recipient FK
        string type
        string title
        string message
        ObjectId relatedProperty FK
        ObjectId relatedUser FK
        ObjectId relatedBooking FK
        string status "unread | read"
    }

    MESSAGE {
        ObjectId _id PK
        ObjectId sender FK
        ObjectId receiver FK
        string text
        string image
        boolean read
    }
```

---

## 📡 API Documentation

### 🔑 Authentication Module (`/api/auth`)

| Method | Endpoint | Auth | Rate Limit | Description | Status Codes |
|---|---|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Strict (50/15m) | Register account & send verification OTP | `201`, `400`, `429` |
| `POST` | `/api/auth/verify-otp` | Public | OTP (50/15m) | Verify email OTP & set auth cookies | `200`, `400`, `429` |
| `POST` | `/api/auth/resend-otp` | Public | OTP (50/15m) | Resend email OTP code | `200`, `400`, `429` |
| `POST` | `/api/auth/login` | Public | Strict (50/15m) | Authenticate user & issue token cookies | `200`, `401`, `429` |
| `POST` | `/api/auth/google-login` | Public | Strict (50/15m) | Verify Google OAuth token & issue session | `200`, `401`, `429` |
| `POST` | `/api/auth/google-register` | Public | Strict (50/15m) | Register via Google OAuth credentials | `201`, `400`, `429` |
| `POST` | `/api/auth/refresh` | Public | Refresh (150/1m) | Issue fresh access token from refresh cookie | `200`, `401`, `429` |
| `POST` | `/api/auth/logout` | Authenticated | None | Blacklist active tokens in Redis & clear cookies | `200`, `401` |
| `POST` | `/api/auth/forgot-password` | Public | Strict (50/15m) | Dispatch password reset OTP to email | `200`, `404`, `429` |
| `POST` | `/api/auth/reset-password` | Public | Strict (50/15m) | Verify OTP & update user password | `200`, `400`, `429` |
| `PATCH` | `/api/auth/profile` | Auth (`tenant`+) | None | Update user profile fields | `200`, `400`, `401` |
| `PATCH` | `/api/auth/change-password` | Auth (`tenant`+) | None | Update password with current password validation | `200`, `400`, `401` |

### 🏠 Property Module (`/api/properties`)

| Method | Endpoint | Auth | Description | Status Codes |
|---|---|---|---|---|
| `GET` | `/api/properties` | Auth (`tenant`+) | Fetch paginated properties with filters (`page`, `limit`, `city`, `minPrice`) | `200`, `401` |
| `GET` | `/api/properties/:propertyId` | Auth (`tenant`+) | Get detailed property specs by ID | `200`, `404` |
| `POST` | `/api/properties` | Landlord/Admin | Create new property listing with images (`multer`) | `201`, `400` |
| `PATCH` | `/api/properties/:propertyId` | Landlord/Admin | Update property specs | `200`, `403` |
| `DELETE` | `/api/properties/:propertyId` | Landlord/Admin | Remove property listing & invalidate Redis cache | `200`, `403` |
| `GET` | `/api/properties/pending-requests` | Landlord/Admin | Get tenant applications for owned properties | `200`, `401` |
| `POST` | `/api/properties/:propertyId/tenants` | Tenant | Submit application to join property | `200`, `400` |
| `DELETE` | `/api/properties/:propertyId/tenants/:tenantId` | Auth | Remove tenant from property | `200`, `403` |
| `POST` | `/api/properties/:propertyId/tenants/:tenantId/accept` | Landlord/Admin | Accept tenant request into property | `200`, `404` |
| `POST` | `/api/properties/:propertyId/tenants/:tenantId/reject` | Landlord/Admin | Reject tenant application request | `200`, `404` |

### 🏋️ Amenity Module (`/api/amenities`)

| Method | Endpoint | Auth | Description | Status Codes |
|---|---|---|---|---|
| `GET` | `/api/amenities` | Auth (`tenant`+) | List active amenities (optional filter `?propertyId=`) | `200`, `401` |
| `GET` | `/api/amenities/:amenityId` | Auth (`tenant`+) | Retrieve specific amenity details | `200`, `404` |
| `POST` | `/api/amenities` | Landlord/Admin | Add amenity facility to property | `201`, `400` |
| `PATCH` | `/api/amenities/:amenityId` | Landlord/Admin | Update amenity hours, price, or capacity | `200`, `403` |
| `DELETE` | `/api/amenities/:amenityId` | Landlord/Admin | Delete amenity facility | `200`, `403` |

### 📅 Booking Module (`/api/bookings`)

| Method | Endpoint | Auth | Description | Status Codes |
|---|---|---|---|---|
| `POST` | `/api/bookings/book` | Tenant | Reserve hourly amenity slot (with overlap check) | `201`, `400` |
| `POST` | `/api/bookings/property/book` | Tenant | Submit booking request for property rental | `201`, `400` |
| `GET` | `/api/bookings/my` | Tenant | Retrieve user's paginated booking history | `200`, `401` |
| `GET` | `/api/bookings/:bookingId` | Tenant | Get single booking details | `200`, `404` |
| `GET` | `/api/bookings/amenity/:amenityId/availability` | Tenant | Query available hourly time slots for date | `200`, `400` |
| `PUT` | `/api/bookings/:bookingId/approve` | Landlord/Admin | Approve pending rental booking | `200`, `403` |
| `PUT` | `/api/bookings/:bookingId/reject` | Landlord/Admin | Reject rental booking request | `200`, `403` |
| `POST` | `/api/bookings/:bookingId/checkin` | Tenant | Process active check-in timestamp | `200`, `400` |
| `POST` | `/api/bookings/:bookingId/checkout` | Tenant | Process active check-out timestamp | `200`, `400` |
| `DELETE` | `/api/bookings/:bookingId` | Tenant | Cancel booking or trigger cancellation request | `200`, `400` |

### 🛠️ Maintenance & KPI Module (`/api/maintenance`)

| Method | Endpoint | Auth | Description | Status Codes |
|---|---|---|---|---|
| `GET` | `/api/maintenance/kpi` | Auth (`tenant`+) | Compute SLA metrics (Avg Resolution Time, Completion Rate %) | `200`, `401` |
| `POST` | `/api/maintenance` | Tenant | Create maintenance issue with image attachment | `201`, `400` |
| `GET` | `/api/maintenance` | Auth (`tenant`+) | List tickets filtered by caller role scope | `200`, `401` |
| `PUT` | `/api/maintenance/:requestId/status` | Landlord/Admin | Transition ticket status (`assigned`, `in_progress`, `resolved`) | `200`, `400` |
| `PUT` | `/api/maintenance/:requestId/assign` | Landlord/Admin | Assign designated staff member ID to ticket | `200`, `404` |
| `POST` | `/api/maintenance/:id/review` | Tenant | Submit performance rating (1-5★) & feedback | `200`, `400` |

---

## ⚡ Socket.IO Events Reference

Rentora uses WebSockets for low-latency bidirectional state updates.

### Connection & Room Protocol
Upon establishing connection, clients MUST emit `register` with their `userId` to join their private user room.

```mermaid
sequenceDiagram
    participant Client as Socket Client
    participant Server as Socket Server Gateway
    participant Peer as Receiver Room (User ID)

    Client->>Server: socket.emit("register", userId)
    Note over Server: Client joins socket room [userId]
    
    Client->>Server: socket.emit("send_message", { sender, receiver, text, image })
    Note over Server: Message persisted to MongoDB
    Server-->>Peer: socket.to(receiver).emit("new_message", messageDoc)
    Server-->>Client: socket.to(sender).emit("message_sent", messageDoc)
    
    Peer->>Server: socket.emit("mark_read", { sender, receiver })
    Server-->>Client: socket.to(sender).emit("messages_read", { reader: receiver })
```

### Event Registry

| Event Name | Direction | Payload Structure | Purpose |
|---|---|---|---|
| `register` | Client $\rightarrow$ Server | `userId: string` | Joins private room identified by User ID |
| `send_message` | Client $\rightarrow$ Server | `{ sender, receiver, text, image }` | Emits chat message, saves to DB & relays |
| `new_message` | Server $\rightarrow$ Client | `Message Document` | Delivered to recipient room upon chat dispatch |
| `message_sent` | Server $\rightarrow$ Client | `Message Document` | Acknowledgment delivered back to sender |
| `mark_read` | Client $\rightarrow$ Server | `{ sender, receiver }` | Updates unread messages status to `true` |
| `messages_read` | Server $\rightarrow$ Client | `{ reader: string }` | Emits read receipts back to original message author |

## ⚙️ Environment Variables

### Backend `.env` Reference

| Variable Name | Required | Description | Default Value | Example Value |
|---|---|---|---|---|
| `PORT` | No | Express server listening port | `5000` | `5000` |
| `DB_CONNECT_STRING` | **Yes** | MongoDB Connection URI | - | `mongodb+srv://user:pass@cluster.mongodb.net/rentora` |
| `JWT_ACCESS_SECRET` | **Yes** | Secret signature key for Access Tokens | - | `super_secret_access_key_32_chars` |
| `JWT_REFRESH_SECRET` | **Yes** | Secret signature key for Refresh Tokens | - | `super_secret_refresh_key_32_chars` |
| `REDIS_HOST` | **Yes** | Host address of Redis instance | - | `127.0.0.1` or `redis-123.c1.region.redislabs.com` |
| `REDIS_PORT` | **Yes** | Port number of Redis instance | - | `6379` or `18920` |
| `REDIS_PASS` | No | Authentication password for Redis Cloud | - | `AuthPassword123` |
| `GOOGLE_CLIENT_ID` | **Yes** | Google OAuth 2.0 Web Client ID | - | `123456789-abc.apps.googleusercontent.com` |
| `EMAIL_SERVICE` | No | Nodemailer transport email provider | `gmail` | `gmail` |
| `EMAIL_USER` | **Yes** | Sender email address for OTP dispatch | - | `notifications@rentora.com` |
| `EMAIL_PASS` | **Yes** | Email account App Password | - | `abcd efgh ijkl mnop` |
| `CLOUDINARY_NAME` | **Yes** | Cloudinary Cloud Name identifier | - | `rentora-cloud` |
| `CLOUDINARY_KEY` | **Yes** | Cloudinary API Public Key | - | `987654321098765` |
| `CLOUDINARY_SECRET` | **Yes** | Cloudinary API Private Secret | - | `aBcDeFgHiJkLmNoPqRsTuVwXyZ` |
| `CLIENT_ORIGIN` | No | CORS allowed client application origin | `http://localhost:5173` | `http://localhost:5173` |

### Frontend `.env` Reference

| Variable Name | Required | Description | Default Value | Example Value |
|---|---|---|---|---|
| `VITE_API_BASE_URL` | **Yes** | Base URL for REST API requests | `http://localhost:5000` | `http://localhost:5000` |
| `VITE_SOCKET_URL` | **Yes** | Target WebSocket server connection URL | `http://localhost:5000` | `http://localhost:5000` |

---

### 🛠️ Production Issue & Resolution: Netlify SPA Routing (404 Error Fix)

> [!NOTE]
> **Issue Identified**: Direct access to sub-routes (e.g. `https://rentora231.netlify.app/login`, `/register`, `/dashboard`) or page refreshes (F5) returned Netlify's **404 Page Not Found** error screen. Additionally, during authentication or Google login/registration, an automated Axios 401 interceptor triggered hard reloads (`window.location.href`), resulting in a 1–2 second UI freeze and broken links.

#### 🚨 Root Cause
1. **Netlify Static File Lookup**: Netlify defaults to static routing. On accessing deep paths like `/login`, Netlify attempts to load `/login/index.html`. Since React Router handles routing dynamically in a Single Page Application (SPA), Netlify fails to find a physical file and returns a 404 page.
2. **Forced Hard Reloads**: The Axios response interceptor executed `window.location.href = '/login'` whenever an unauthenticated API call or refresh token check failed. When triggered while on public routes (like `/login` or `/register`), this forced a full browser reload that hit Netlify's 404 route handler.

#### 🔧 How It Was Resolved
1. **Netlify SPA 200 Rewrite Rules**:
   - Created `frontend/public/_redirects` containing:
     ```text
     /*    /index.html   200
     ```
   - Created `frontend/netlify.toml` and root `netlify.toml` containing:
     ```toml
     [[redirects]]
       from = "/*"
       to = "/index.html"
       status = 200
     ```
   - *Effect*: Configures Netlify to redirect all non-file route requests to `index.html` with an HTTP status `200`, delegating route resolution to React Router.

2. **Smart Axios 401 Interceptor**:
   - Updated `frontend/src/utility/axiosInstance.js` to inspect `window.location.pathname` before redirecting.
   - Bypassed automatic login redirection if the current route is already a public authentication page (`/login`, `/register`, `/verify-email`, `/forgot-password`).

3. **Client-Side React Router Navigation**:
   - Replaced all legacy `window.location.href` invocations in `Dashboard.jsx` and `Bookings.jsx` with React Router's native `useNavigate()` hook to preserve client state and avoid full reloads.
