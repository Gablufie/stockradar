# StockRadar v1.0

**Run your shop. Grow your business.**

Inventory intelligence and capital recovery for small African retailers.

![Version](https://img.shields.io/badge/version-1.0-blue) ![Status](https://img.shields.io/badge/status-live-brightgreen) ![Languages](https://img.shields.io/badge/languages-English%20%7C%20Kiswahili-blue)

## Live application

🚀 **[Launch StockRadar](https://stockradar-ashy.vercel.app/)**

Create a shop account and explore the application using sample inventory.

## About

StockRadar helps small shops understand what is selling, what is running out and where money is tied up in unsold stock. It combines everyday inventory and sales management with practical recommendations, without requiring technical expertise.

**Built for Africa. Designed for simplicity.**

## Features

| Feature | Business value |
| --- | --- |
| Daily dashboard | Monitor sales, gross profit, units sold and best sellers. |
| Inventory management | Manage quantities, costs, prices and expiry dates. |
| Quick sales | Record purchases through a shopping basket and reverse recorded sales when needed. |
| Stock intelligence | Identify slow-moving stock, expiry risks and restocking needs. |
| Capital recovery | Create cost-aware discounts and track recovery campaign performance. |
| Demand forecasting | Explore estimated demand, revenue and stock risks. |
| Business reports | Review daily performance and capital invested in inventory. |
| Private shop accounts | Keep each shop's inventory and sales separate. |
| Localization | Switch between English and Kiswahili. |
| Responsive design | Use the application on desktop and mobile browsers. |

## Application overview

- **Home / Mwanzo:** Daily business performance and actionable advice.
- **My Stock / Bidhaa:** Products, sales basket, stock details and special offers.
- **Reports / Ripoti:** Business performance and detailed forecasts.

![StockRadar application overview](docs/stockradar-overview.png)

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, CSS |
| Backend | Python, FastAPI, Pydantic |
| Authentication | Firebase Authentication |
| Database | Firebase Cloud Firestore |
| Analytics | Historical sales averages, inventory risk heuristics and holdout validation |
| Hosting | Vercel (frontend and backend) |
| Version control | Git and GitHub |

## Architecture

```mermaid
flowchart LR
    U[Shop owner] --> W[React frontend]
    W --> A[Firebase Authentication]
    W -->|REST API and bearer token| B[FastAPI backend]
    B -->|Verify ID token| A
    B -->|Shop-scoped operations| D[(Cloud Firestore)]
    B --> F[Inventory analysis and forecasting]
```

- Web application: https://stockradar-ashy.vercel.app/
- Backend health endpoint: https://stockradar-backend.vercel.app/
- Currency: Tanzanian shillings (TSh).
- Daily reporting timezone: East Africa Time (Africa/Dar_es_Salaam).

## Security and data isolation

- Firebase email/password authentication and server-side ID token verification.
- Private inventory and sales operations scoped to the authenticated shop owner's UID.
- Firestore rules deny direct client database access; the backend uses the Admin SDK.
- Transactional checkout, restocking and sale reversal operations.
- Input validation, configurable CORS and per-process API rate limiting.
- Service-account credentials and environment-specific configuration excluded from version control.

These controls have undergone local functional and cross-account checks, but are not a substitute for an independent security audit. The in-memory rate limiter is not a distributed quota across serverless instances.

## Getting started locally

### Prerequisites

- Python 3.11 (development environment used for the backend).
- Node.js 24 and npm (development environment used for the frontend).
- A separate Firebase development project with Firestore, email/password Authentication and a registered web application.

### 1. Clone the repository

```bash
git clone https://github.com/Gablufie/stockradar.git
cd stockradar
```

### 2. Configure and start the backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
```

Place your development Firebase service-account JSON in `backend/serviceAccountKey.json`, or configure `FIREBASE_SERVICE_ACCOUNT_JSON` securely in the environment. Never commit service-account credentials. Apply the repository's `firestore.rules` to your development Firestore project.

```bash
uvicorn main:app --reload
```

The backend runs at `http://127.0.0.1:8000` by default.

### 3. Configure and start the frontend

In another terminal, from the repository root:

```bash
cd frontend
npm ci
cp .env.example .env.local
```

Edit `.env.local` with your Firebase web app configuration:

```dotenv
VITE_API_BASE=http://127.0.0.1:8000
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_APP_ID=your_firebase_app_id
```

Ensure the development host is authorized in Firebase Authentication when required. Do not put Admin SDK credentials in any `VITE_` variable.

```bash
npm run dev
```

Open `http://localhost:5173`.

### Deployment configuration

The frontend and backend are deployed as separate Vercel projects using their respective root directories. Configure the frontend variables above with the deployed API URL and the backend variables below through the hosting environment:

| Backend variable | Purpose |
| --- | --- |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Private Firebase Admin SDK credentials |
| `CORS_ORIGINS` | Comma-separated permitted frontend origins |
| `API_RATE_LIMIT` | Per-user, per-process request limit per minute (default: 180) |

## Testing

Backend (with development environment activated):

```bash
cd backend
python -m unittest discover -v
python -m pip check
```

Frontend (from repository root):

```bash
cd frontend
npm run build
npm audit
```

Development checks have included six forecasting unit tests, successful frontend builds, authentication, checkout and cross-account access tests. Use disposable accounts and inventory when testing production workflows.

## Development status and roadmap

StockRadar v1.0 is a live, independently developed prototype available for evaluation.

- [x] Inventory and quick sales
- [x] Stock risk analysis and demand forecasting
- [x] Capital recovery campaigns
- [x] English and Kiswahili interface
- [x] Responsive web application
- [x] Authentication and shop-level isolation
- [x] Cloud deployment
- [ ] Further production testing and security review
- [ ] Structured usability testing with local retailers
- [ ] Public interactive demo with isolated sample data
- [ ] Downloadable Android APK

## Limitations

Forecasts are estimates based on available sales history, not guarantees. Risk scores use heuristic rules. Gross profit does not deduct operating expenses. StockRadar records sales but does not process or verify customer payments. Internet access is required for normal operation. Production monitoring, backup procedures and broader security validation remain areas for improvement.

## Feedback

Suggestions and bug reports are welcome through [GitHub Issues](https://github.com/Gablufie/stockradar/issues). Please do not include private business information or credentials in public reports.

## Author

Developed independently by [Gablufie](https://github.com/Gablufie) as a software engineering portfolio project focused on practical African business solutions.

**Built for Africa. Designed for simplicity.**
