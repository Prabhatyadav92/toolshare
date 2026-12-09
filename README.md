# 🔧 ToolShare India

**Padosi se maango, padosi ko do.** A neighbourhood tool-lending platform built with the MERN stack for Indian housing societies and colonies. Residents can list idle tools they own (drills, ladders, pressure washers, lawn mowers, idli steamers, sewing machines, and more) and neighbours can borrow them for specific date ranges—either free or for a daily fee with an optional refundable deposit.

Built by [Prabhat Yadav](https://github.com/Prabhatyadav92) ([LinkedIn](https://linkedin.com/in/prabhat-yadav-dev)), B.Tech Computer Science (2027), IEC College of Engineering and Technology, Greater Noida.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture & Project Structure](#architecture--project-structure)
- [Data Models](#data-models)
- [API Reference](#api-reference)
- [Getting Started (Local Development)](#getting-started-local-development)
- [Environment Variables](#environment-variables)
- [Deployment (Render)](#deployment-render)
- [CI Workflow](#ci-workflow)
- [License](#license)

---

## Features

### Authentication & Accounts
- **JWT Authentication**: Sign up and log in with `bcryptjs`-hashed passwords (10 salt rounds, minimum 8 characters) and 7-day JWTs stored in `localStorage`.
- **Route Protection & Redirects**: Protected routes (`/dashboard`, `/tools/new`, `/tools/:id/edit`) redirect unauthenticated users to `/login` and return them to their target page after login (including from the Borrow modal). Authenticated users visiting `/login` or `/register` are automatically redirected.
- **Session Handling**: Validates existing tokens on startup via `GET /api/auth/me` and clears expired/invalid sessions automatically on `401` responses.
- **Rate Limiting**: In-memory per-IP rate limiting on `/api/auth/login` and `/api/auth/register` (20 requests per 15-minute window).

### Tool Listings & Discovery
- **Create, Edit, Pause & Delete**: Owners can list tools with category, condition, city, locality, per-day fee in `₹` (`0` = Free), refundable deposit in `₹`, description, `http(s)://` image URL with live preview, and an **Instant Book** toggle.
- **Search & Filters**: Debounced filtering by keyword (`q` matching name, description, subcategory, or locality), city, category (`Power Tools`, `Hand Tools`, `Gardening`, `Home & Cleaning`, `Kitchen`, `Ladders`, `Outdoor`, `Other`), availability (`Available now`), and `Free to borrow`.
- **Saved Wishlist**: Bookmark tools locally in `localStorage` (`toolshare_favs`) without requiring login, and filter the catalog to saved items.
- **Grid & Neighbourhood Map Views**: Switch between a responsive card grid and an illustrated locality map grouping tools by locality/city.
- **Live Platform Stats**: Real-time counts of listed tools, joined members, and covered cities served from `/api/stats`.

### Borrowing, Approvals & Reviews
- **Date-Range Booking**: Borrowers select pick-up and return dates (up to 60 days per booking) with optional preferred pick-up window and message to the lender.
- **Double-Booking Protection**: Checks overlapping `approved` bookings before creation/approval and re-checks after saving instant bookings to guard against race conditions; prevents duplicate pending requests for overlapping dates and blocks owners from borrowing their own tools.
- **Instant Book vs. Owner Approval**: Tools with `instantBook` enabled are approved immediately; others start as `pending` for the lender to approve or decline.
- **Owner & Borrower Dashboard**:
  - **Requests for my tools**: View incoming requests with a live pending count badge in the header; approve, decline, or mark approved loans as returned.
  - **My borrowings**: Track booking status (`pending`, `approved`, `declined`, `cancelled`, `returned`), cancel pending/approved bookings, and submit a 1–5★ review once returned.
  - **My tools**: Pause/resume tool availability or jump to edit listings.
- **Ratings & Lender Badges**: Borrower reviews roll up into each tool's `ratingAvg` and `ratingCount`, and lenders earn badges based on completed (`returned`) loans:
  - `New Lender` (0–1 completed loans)
  - `Trusted Lender` (2–4 completed loans)
  - `Super Lender` (5+ completed loans)

---

## Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React 18, React Router DOM 6, Vite 5, Tailwind CSS 4 (`@tailwindcss/vite`), `lucide-react` |
| **Backend** | Node.js (18+), Express 4, JSON Web Tokens (`jsonwebtoken`), `bcryptjs`, `cors`, `dotenv` |
| **Database** | MongoDB (Atlas or local) with Mongoose 8; optional `mongodb-memory-server` fallback in dev |
| **Deployment & CI** | Render (`render.yaml` single web service), GitHub Actions (`.github/workflows/ci.yml`) |

---

## Architecture & Project Structure

In development, Vite runs on `http://localhost:5173` and proxies `/api` requests to Express on `http://localhost:5001`. In production, the Express server serves the built React bundle from `client/dist` alongside `/api/*` endpoints as a single service.

```text
toolshare/
├── client/                         # React + Vite + Tailwind CSS frontend
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js              # Dev server (:5173) + /api proxy to :5001
│   └── src/
│       ├── App.jsx                 # Routes, Protected wrapper, ScrollManager
│       ├── AuthContext.jsx         # Auth state, login/register/logout, 401 listener
│       ├── ToastContext.jsx        # Accessible toast notification provider
│       ├── api.js                  # Fetch wrapper, token storage, ₹/date helpers, useStats
│       ├── constants.js            # Categories, conditions, emojis, builder profile
│       ├── styles.css              # Tailwind CSS entry + toast/modal animations
│       ├── useFavorites.js         # LocalStorage wishlist hook
│       ├── components/
│       │   ├── BorrowModal.jsx     # Date picker, cost breakdown, login prompt, booking submit
│       │   ├── Layout.jsx          # AnnouncementBar, responsive Header, Footer
│       │   └── ToolCard.jsx        # Tool card, ToolImage fallback, Stars, PriceTag
│       └── pages/
│           ├── Dashboard.jsx       # Lender requests, borrower history, tool management
│           ├── Home.jsx            # Hero, search/filter bar, grid & locality map views
│           ├── Login.jsx           # Email/password login + authenticated redirect
│           ├── Register.jsx        # Account creation + authenticated redirect
│           ├── ToolDetail.jsx      # Tool details, booked dates, reviews, borrow trigger
│           └── ToolForm.jsx        # Create/edit tool listing form
├── server/                         # Express API + Mongoose models
│   ├── db.js                       # MongoDB connection + dev in-memory fallback
│   ├── package.json
│   ├── seed.js                     # Demo seeder (6 users, 10 tools, 14 completed reviews)
│   ├── server.js                   # Express app, security headers, rate limiters, SPA static serving
│   ├── middleware/
│   │   ├── auth.js                 # JWT signing (7d) & Bearer token verification
│   │   └── rateLimit.js            # In-memory IP rate limiter for auth endpoints
│   ├── models/
│   │   ├── Booking.js              # Booking schema, statuses, embedded review subdocument
│   │   ├── Tool.js                 # Tool schema, categories, conditions, rating rollups
│   │   └── User.js                 # User schema, email validation, bcrypt pre-save hook
│   └── routes/
│       ├── auth.js                 # /api/auth/*
│       ├── bookings.js             # /api/bookings/*
│       ├── stats.js                # /api/stats
│       └── tools.js                # /api/tools/*
├── .github/workflows/ci.yml        # Server syntax check + client production build
├── package.json                    # Root workspace scripts (dev, build, start, seed)
└── render.yaml                     # Render Blueprint deployment configuration
```

---

## Data Models

### `User` (`server/models/User.js`)
- `name` (String, required, max 60)
- `email` (String, required, unique, lowercase, regex-validated)
- `password` (String, required, min 8 chars, `select: false`, hashed via `bcryptjs` pre-save hook)
- `locality`, `city`, `country` (default `'India'`), `lat`, `lng`

### `Tool` (`server/models/Tool.js`)
- `owner` (ObjectId ref `User`, required)
- `name` (String, required, max 90), `description` (max 1000), `subcategory` (max 40)
- `category` (`Power Tools`, `Hand Tools`, `Gardening`, `Home & Cleaning`, `Kitchen`, `Ladders`, `Outdoor`, `Other`)
- `condition` (`Like New`, `Excellent`, `Good`, `Fair`, `Heavy Duty`)
- `locality`, `city` (required), `country` (default `'India'`), `lat`, `lng`, `imageUrl`
- `pricePerDay` (Number `>= 0`, INR; `0` = free), `deposit` (Number `>= 0`, INR)
- `instantBook` (Boolean), `available` (Boolean)
- `ratingAvg`, `ratingCount`

### `Booking` (`server/models/Booking.js`)
- `tool` (ObjectId ref `Tool`), `owner` (ObjectId ref `User`), `borrower` (ObjectId ref `User`)
- `startDate`, `endDate`, `days` (1–60), `rentalCost`, `deposit`, `instant`
- `pickupWindow` (max 60 chars), `message` (max 500 chars)
- `status`: `pending` | `approved` | `declined` | `cancelled` | `returned`
- `review`: `{ rating (1–5), comment (max 500), createdAt }`

---

## API Reference

All routes are mounted under `/api`. Protected routes require `Authorization: Bearer <token>`.

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| `GET` | `/api/health` | No | Health check (`{ ok: true, time }`) |
| `GET` | `/api/stats` | No | Total members, tools, approved/returned borrows, and distinct cities |
| `POST` | `/api/auth/register` | No | Register a new user (rate-limited; returns JWT + user) |
| `POST` | `/api/auth/login` | No | Authenticate user (rate-limited; returns JWT + user) |
| `GET` | `/api/auth/me` | Yes | Get current authenticated user |
| `GET` | `/api/tools` | No | Search/filter tools (`q`, `category`, `city`, `locality`, `available`, `free`, `lat`, `lng`, `maxKm`) |
| `GET` | `/api/tools/stats/summary` | No | Tool/lender/free-tool/completed-loan counts |
| `GET` | `/api/tools/mine/list` | Yes | List tools owned by the current user |
| `GET` | `/api/tools/:id` | No | Get tool details with decorated `borrowsCount` and owner badge |
| `GET` | `/api/tools/:id/availability` | No | Get `approved` booking date ranges for a tool |
| `GET` | `/api/tools/:id/reviews` | No | Get up to 50 recent borrower reviews for a tool |
| `POST` | `/api/tools` | Yes | Create a new tool listing |
| `PUT` | `/api/tools/:id` | Yes | Update a tool listing (owner only) |
| `DELETE` | `/api/tools/:id` | Yes | Delete a tool listing (owner only; blocked if `pending`/`approved` bookings exist) |
| `POST` | `/api/bookings` | Yes | Request or instant-book a tool for a date range |
| `GET` | `/api/bookings/mine` | Yes | List bookings made by the current user |
| `GET` | `/api/bookings/incoming` | Yes | List booking requests for tools owned by the current user |
| `PATCH` | `/api/bookings/:id/status` | Yes | Transition status: `approved`/`declined`/`returned` (owner) or `cancelled` (borrower) |
| `POST` | `/api/bookings/:id/review` | Yes | Leave a 1–5★ review on a `returned` booking (borrower only) |

---

## Getting Started (Local Development)

### Prerequisites
- **Node.js 18+**
- A **MongoDB** URI (e.g., a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster) or a local MongoDB instance.
  - If `MONGO_URI` is unset (or points to `localhost`) and no local MongoDB is running, development mode falls back to `mongodb-memory-server` and automatically seeds demo data on startup (data resets on restart). Production mode never uses the in-memory fallback.

### Setup & Run

```bash
# 1. Clone the repository
git clone https://github.com/Prabhatyadav92/toolshare.git
cd toolshare

# 2. Install root, server, and client dependencies
npm run install-all

# 3. Configure server/.env (see Environment Variables below)

# 4. (Optional) Seed sample data once: 6 users, 10 tools, 14 reviews
npm run seed

# 5. Start both API (:5001) and Vite frontend (:5173)
npm run dev
```

> **Warning:** `npm run seed` wipes all existing `User`, `Tool`, and `Booking` documents. If the database already contains users, it exits with an error unless you pass `--force`:
> ```bash
> npm run seed -- --force
> ```
> Demo account created by the seed script: `prabhat@example.com` / `password123`.

### Useful Root Scripts

| Script | Command | Purpose |
|---|---|---|
| `npm run install-all` | Installs root, `server/`, and `client/` packages | Initial setup |
| `npm run dev` | Runs `server` and `client` together via `concurrently` | Local development |
| `npm run server` | Starts Express API on `:5001` | Backend only |
| `npm run client` | Starts Vite dev server on `:5173` | Frontend only |
| `npm run build` | Installs client deps and builds `client/dist` | Production frontend bundle |
| `npm start` | Starts Express server (serves `client/dist` if present) | Production run |
| `npm run seed` | Runs `server/seed.js` | Seed demo dataset |

To test the production build locally:

```bash
npm run build && NODE_ENV=production npm start
```

Then open `http://localhost:5001`.

---

## Environment Variables

Place backend environment variables in `server/.env` (git-ignored; never commit secrets):

| Variable | Scope | Required | Default | Purpose |
|---|---|---|---|---|
| `MONGO_URI` | Server | Yes (prod) | `mongodb://127.0.0.1:27017/toolshare` | MongoDB connection string |
| `JWT_SECRET` | Server | Yes (prod) | Dev fallback warning in non-prod | Secret key for signing/verifying JWTs |
| `PORT` | Server | No | `5001` | HTTP port for Express |
| `NODE_ENV` | Server | No | — | Set to `production` when deployed (enables `trust proxy` and strict env checks) |
| `VITE_API_URL` | Client | No | `/api` | Override API base URL if frontend and backend are hosted separately |

---

## Deployment (Render)

`render.yaml` configures ToolShare India as a single Node web service on Render:

1. Push the repository to GitHub.
2. In MongoDB Atlas **Network Access**, allow `0.0.0.0/0` (or your cloud host's outbound IPs).
3. In [Render](https://render.com), choose **New > Blueprint** and select this repository.
   - **Build command**: `npm install --prefix server && npm install --include=dev --prefix client && npm run build --prefix client`
   - **Start command**: `npm start --prefix server`
   - **Health check**: `/api/health`
4. Provide your `MONGO_URI` when prompted (`JWT_SECRET` is auto-generated by Render).
5. Optionally seed initial data from your local machine once `server/.env` points to the same Atlas database: `npm run seed`.

---

## CI Workflow

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every push to `main` and every pull request:
1. Installs server and client dependencies (`npm ci --prefix server` and `npm ci --prefix client`) on Node 20.
2. Syntax-checks all backend JavaScript files (`server/*.js`, `server/routes/*.js`, `server/models/*.js`, `server/middleware/*.js`) via `node --check`.
3. Builds the frontend (`npm run build --prefix client`).

---

## License

MIT — see [LICENSE](LICENSE).
