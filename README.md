# TastyTown Food Delivery Platform

**Tagline:** *Good Food. Great Mood.*

TastyTown is a full-stack Indian food delivery ecosystem featuring four role-based portals (**Customer Application**, **Restaurant Partner Dashboard**, **Delivery Partner Dashboard**, and **Admin Dashboard**) built with **React + Vite + Tailwind CSS** on the frontend and **Python + Django + Django REST Framework + JWT + Django Channels + PostgreSQL** on the backend.

---

## Brand Identity
- **Town Orange:** `#F45135` (Primary actions & CTAs)
- **Chilli Red:** `#E92D24` (Offers, alerts, highlights)
- **Coffee Brown:** `#32170F` (Headings & dark UI)
- **Sunshine Yellow:** `#FFB629` (Badges & ratings)
- **Cream White:** `#FFF3E8` (Warm backgrounds)
- **Typography:** `Poppins` (Headings) & `Inter` (Body/UI)

---

## Architecture & Project Structure
```text
TastyTown/
├── backend/                  # Django + DRF + Channels + SimpleJWT + drf-spectacular
│   ├── config/               # settings.py, urls.py, asgi.py, wsgi.py
│   ├── apps/
│   │   ├── accounts/         # Custom User, Notification, JWT Auth, Admin APIs
│   │   ├── customers/        # CustomerProfile, Address, Favourite, Dashboard
│   │   ├── restaurants/      # Restaurant, RestaurantProfile, FoodCategory, PromotionalBanner
│   │   ├── menu/             # FoodItem, FoodCustomization
│   │   ├── cart/             # Cart, CartItem (backend totals + single-restaurant guard)
│   │   ├── orders/           # Order (8-stage lifecycle), OrderItem, OrderStatusHistory, WS Consumers
│   │   ├── payments/         # Payment, Refund, Razorpay test/mock + webhook verification
│   │   ├── coupons/          # Coupon, CouponUsage
│   │   ├── delivery/         # DeliveryPartner, DeliveryAssignment, DeliveryLocation
│   │   ├── reviews/          # Review (eligible delivered orders only)
│   │   └── support/          # SupportTicket
│   ├── tests/                # Automated API & business-logic test suite
│   ├── seed.py               # Realistic Indian food demo seeder
│   └── requirements.txt
├── frontend/                 # React 18 + Vite + Tailwind CSS + Framer Motion + Lucide React
│   └── src/
│       ├── components/
│       ├── context/          # AuthContext, CartContext, ToastContext
│       ├── layouts/
│       ├── pages/            # Public, Customer, Restaurant, Delivery, Admin portals
│       └── services/         # Axios JWT client with refresh rotation
├── docs/
├── docker-compose.yml        # PostgreSQL 16 + Redis 7 + Backend + Frontend
└── .env.example
```

---

## Quickstart (Local Development)

### 1. Backend Setup
```bash
cd TastyTown/backend
python -m venv .venv
.venv\Scripts\activate        # Windows (or source .venv/bin/activate on macOS/Linux)
pip install -r requirements.txt
```

Configure `.env` in `TastyTown/backend/.env` (copy from `TastyTown/.env.example`):
- **PostgreSQL (Production / Docker):** Set `USE_SQLITE=False` and configure `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`.
- **SQLite (Local zero-config fallback):** Set `USE_SQLITE=True` when PostgreSQL isn't running locally.

Apply migrations and seed demo data:
```bash
python manage.py migrate
python manage.py seed_tastytown
```

Start the ASGI server (supports REST APIs + WebSockets):
```bash
daphne -b 127.0.0.1 -p 8000 config.asgi:application
```
- Swagger API Docs: `http://127.0.0.1:8000/api/docs/`

### 2. Frontend Setup
```bash
cd TastyTown/frontend
npm install
npm run dev
```
Open `http://localhost:5173`.

### 3. Docker Compose (PostgreSQL + Redis + Full Stack)
```bash
docker compose up --build
```

---

## External Integrations & Dev/Mock Modes
When API keys are left blank in `.env`, TastyTown activates clearly labelled **Dev Mock Modes**:
1. **Razorpay (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`):** Uses `DEV_MOCK_MODE` checkout modal supporting both payment authorization and simulated payment failure/retry flows. Provide Razorpay test keys to activate live test-mode signature verification.
2. **Google Maps (`VITE_GOOGLE_MAPS_API_KEY`):** Shows interactive live route & rider coordinate tracking card; add an API key to embed interactive Google Maps tiles.
3. **Firebase Cloud Messaging (`FIREBASE_CREDENTIALS_PATH`):** Persists in-app notifications & pushes over WebSockets; add service account JSON path to activate FCM push delivery.
4. **Cloudinary (`CLOUDINARY_*`):** Supports image URLs & local media storage when keys are blank.

---

## Demo Accounts (Development Only)
| Role | Email | Password | Portal |
| :--- | :--- | :--- | :--- |
| **Customer** | `customer@tastytown.in` | `Customer@123` | `/customer/dashboard` |
| **Restaurant Partner** | `partner@tastytown.in` | `Partner@123` | `/restaurant/dashboard` |
| **Delivery Partner** | `delivery@tastytown.in` | `Delivery@123` | `/delivery/dashboard` |
| **Administrator** | `admin@tastytown.in` | `Admin@123` | `/admin/dashboard` |

---

## Automated Tests
Run the Django test suite covering registration, invalid login, RBAC, empty cart checkout, unavailable items, cross-restaurant cart conflict, expired coupons, idempotent checkout, payment failure/retry/duplicate callback, order lifecycle, cancellation, reviews, and admin analytics:
```bash
cd TastyTown/backend
python manage.py test tests.test_api -v 2
```
