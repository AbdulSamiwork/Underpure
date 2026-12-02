# UnderPure

<p align="center">
  <img src="https://www.underpure.com/logo.png" alt="UnderPure logo" width="120" />
</p>

<h3 align="center">UnderPure Official Store</h3>

<p align="center">
  A full-stack e-commerce platform for premium clothing, lingerie, intimate wear, and apparel.
</p>

<p align="center">
  <a href="https://www.underpure.com/">Live Store</a> ·
  <a href="https://www.instagram.com/underpure_official">Instagram</a>
</p>

---

## Overview

**UnderPure** is a full-stack online shopping platform built around a customer storefront and an administration dashboard. The storefront lets customers discover products, browse collections, choose product variants, manage a cart and wishlist, create accounts, and place orders. The admin area provides tools for managing the store catalogue, orders, customers, promotions, content, and site settings.

The repository is organized into three main application areas:

- **Frontend** — React-based customer storefront and admin experience.
- **Backend** — PHP API, business logic, and MySQL database integration.
- **WhatsApp Bridge** — A separate Node.js service that connects to WhatsApp for message delivery.

The live storefront is available at [underpure.com](https://www.underpure.com/).

## Key Features

### Customer storefront

- Homepage with configurable hero content, category banners, featured sections, new arrivals, best sellers, and brand content.
- Product collections with category navigation, search, filters, sorting, and product grids.
- Product detail pages with image galleries, color and size selection, stock-aware add-to-cart controls, recommendations, and product reviews.
- Shopping cart and checkout with shipping, taxes, promotional discounts, and loyalty-related calculations.
- Customer accounts, authentication, profile and address management, and order history.
- Wishlist, product reviews, and review voting.
- Returns, FAQs, contact information, size guide, and other customer support pages.
- Loyalty programme with UPcoins, membership tiers, and benefits.

### Store administration

- Admin dashboard and store analytics.
- Product, category, size-class, badge, and inventory management.
- Order and customer management.
- Promotions and discount-code management.
- Reviews moderation and return-request management.
- Homepage, storefront, navigation, and content-page settings.
- Configurable checkout, cart, account, loyalty, and other storefront content.

### Platform capabilities

- Responsive customer experience for desktop and mobile.
- Google OAuth integration.
- Cloudinary-based image and media delivery.
- PostEx shipping integration and order-status workflow.
- Optional WhatsApp messaging through the separate bridge service.
- SEO metadata, Open Graph previews, and structured product/site data.
- Lazy-loaded storefront sections and client-side catalogue caching.

> Feature availability can depend on backend configuration, credentials, database state, and the services enabled for a deployment.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, JavaScript ES modules |
| Build tooling | Vite 8 |
| Styling | Tailwind CSS 3, PostCSS |
| Routing | React Router 7 |
| State management | Zustand |
| UI utilities | Lucide React, Sonner |
| Authentication | PHP API, Google OAuth client integration |
| Backend | PHP |
| Database | MySQL with PDO |
| Media | Cloudinary |
| Shipping | PostEx |
| WhatsApp service | Node.js, Express, Baileys |

## Repository Structure

```text
Underpure/
├── Frontend/
│   ├── public/                 # Static assets, fonts, icons and images
│   ├── src/
│   │   ├── components/         # Shared storefront and admin components
│   │   ├── hooks/              # Reusable React hooks
│   │   ├── lib/                # API clients and utilities
│   │   ├── pages/              # Storefront, account, checkout and admin pages
│   │   ├── store/              # Zustand application stores
│   │   ├── App.jsx             # Main application and routing shell
│   │   └── main.jsx            # Frontend bootstrap
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/                 # Database, CORS and integration configuration
│   ├── controllers/            # API controllers and business logic
│   ├── helpers/                # Shared backend helpers
│   ├── middleware/             # Authentication and rate limiting
│   ├── migrations/             # Database migrations and migration runner
│   ├── routes/                 # API route dispatcher
│   ├── schema.sql              # Database schema reference
│   ├── services/                # Backend services (where present)
│   └── index.php               # API entry point
│
├── backend/whatsapp-bridge/
│   ├── server.js               # WhatsApp bridge service
│   └── package.json
│
├── logo.png
└── readme.md
```

## Getting Started

### Prerequisites

Prepare the following before running the project:

- Node.js and npm for the frontend and WhatsApp bridge.
- A PHP runtime with PDO and the MySQL PDO driver enabled.
- A MySQL database.
- Valid credentials and configuration for any external services you intend to enable.

### 1. Clone the repository

```bash
git clone https://github.com/AbdulSamiwork/Underpure.git
cd Underpure
```

### 2. Configure the backend

1. Create/configure the MySQL database for the application.
2. Configure the backend environment file at `backend/.env` with the database connection values expected by `backend/config/db.php`.
3. Review the integration configuration for services you plan to use. Keep all private API credentials outside public source control.
4. Configure your PHP web server so the backend API entry point is reachable by the frontend.
5. Apply the database migrations using the project's migration runner when setting up or upgrading the database:

```bash
cd backend
php migrations/run.php
```

The repository includes `backend/schema.sql` as a schema reference. Use the migration runner and the schema files appropriate to the checked-out version of the project.

### 3. Install and run the frontend

Open a terminal in the repository root:

```bash
cd Frontend
npm install
npm run dev
```

Vite is configured to serve the development frontend on port `5173`.

For a production build:

```bash
npm run build
npm run preview
```

To run the linter:

```bash
npm run lint
```

Make sure the frontend API base URL resolves to your running backend. The API client obtains this through the shared `getApiBaseUrl()` utility.

### 4. Run the WhatsApp bridge (optional)

The WhatsApp bridge is a separate Node.js service. From the repository root:

```bash
cd backend/whatsapp-bridge
npm install
npm start
```

The service starts on port `3001` by default and displays a QR code in the terminal for WhatsApp device linking. Keep the bridge running only when WhatsApp messaging is required, and protect its endpoints before exposing it beyond a trusted environment.

## Configuration and Integrations

| Integration | Purpose |
|---|---|
| MySQL | Stores users, products, categories, orders, reviews, settings, and related records |
| Google OAuth | Customer sign-in/sign-up option |
| Cloudinary | Product and storefront image/media delivery |
| PostEx | Shipping and order tracking integration |
| WhatsApp Bridge | Optional WhatsApp message sending via Baileys |

Do not commit real database passwords, OAuth secrets, Cloudinary secrets, shipping tokens, WhatsApp session files, or other private credentials. Use environment variables or deployment secrets and rotate any credential that has been exposed in source control.

## Security Notes

- Keep `backend/.env` and production credentials private.
- Do not commit customer data, database dumps, order exports, logs, or WhatsApp authentication/session data.
- Restrict admin access and protect backend endpoints with the application's authentication and authorization controls.
- Use HTTPS in production.
- Review external-service credentials and allowed origins before deployment.

## Development Notes

- Frontend application code lives in `Frontend/src/`.
- Shared API request helpers live in `Frontend/src/lib/api/`.
- Global client state is managed in `Frontend/src/store/`.
- Backend request handling starts at `backend/index.php` and is dispatched through `backend/routes/api.php`.
- Database changes should be managed through the migration system and kept consistent with the schema reference.
- The WhatsApp bridge has its own dependencies and lifecycle; it is not required to run the storefront itself.

## Contributing

1. Create a feature branch.
2. Keep changes focused and follow the existing folder structure.
3. Run the frontend lint and production build before submitting frontend changes.
4. Test the relevant API, database, checkout, and integration workflows.
5. Open a pull request with a clear summary and test notes.

## License

No license file was identified at the repository root. Unless a license is added, the project remains subject to its copyright holder's rights.

---

<p align="center">
  <strong>UnderPure</strong><br />
  Premium clothing, lingerie & everyday intimates.
</p>
