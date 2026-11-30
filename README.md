# E-Commerce & Live Inventory Management System

This is a full-stack backend-focused e-commerce and real-time inventory management platform built with **Node.js**, **Express.js**, **MongoDB**, **Mongoose**, and **Socket.IO**. Developed following strict **MVC architecture**, it implements secure JWT authentication, Role-Based Access Control (RBAC), atomic inventory updates, MongoDB aggregation analytics, event-driven architecture via Node's `EventEmitter`, and real-time WebSocket notifications.

---

## Table of Contents

* [Features](#features)
* [Architecture](#architecture)
* [Tech Stack & Syllabus Alignment](#tech-stack--syllabus-alignment)
* [Project Folder Structure](#project-folder-structure)
* [Prerequisites](#prerequisites)
* [Installation & Setup](#installation--setup)
* [Environment Variables](#environment-variables)
* [Database Seeding & Demo Credentials](#database-seeding--demo-credentials)
* [REST API Documentation](#rest-api-documentation)
* [Real-Time Events (EventEmitter & Socket.IO)](#real-time-events-eventemitter--socketio)
* [Database Design & Indexes](#database-design--indexes)
* [Testing & Verification](#testing--verification)

---

## Application Preview

![Shoply Store Application Preview](docs/app-preview.png)

---

## Features

* **Role-Based Authentication & Authorization (RBAC):**
  * Secure registration and login using `bcryptjs` password hashing.
  * Dual-token authentication flow (**JWT Access Tokens** + **Refresh Tokens**) with logout token invalidation.
  * Three distinct user roles (**Customer**, **Seller**, **Admin**) with role-specific UI routing and backend middleware enforcement.
* **Product & Category Management:**
  * Full CRUD operations for products and categories.
  * Full-text search, category filtering, price-range filtering, sorting, and pagination.
  * Ownership validation ensuring sellers can only modify or restock their own listings.
* **Shopping Cart & Atomic Checkout:**
  * Server-side cart total computation in **Indian Rupees (₹)** to prevent client-side price tampering.
  * Atomic stock deduction (`$inc` with `$gte` filter) and automatic rollback protection to prevent overselling or negative stock during concurrent orders.
  * Order cancellation workflow that automatically restores inventory stock.
* **Real-Time Alerts & Event-Driven Architecture:**
  * Decoupled internal domain events (`orderPlaced`, `stockLow`, `orderStatusUpdated`) powered by Node.js `EventEmitter`.
  * Live browser toast broadcasts via **Socket.IO** when new orders arrive, order statuses change, or stock drops below the configured threshold.
* **Analytics & Reporting:**
  * MongoDB aggregation pipelines generating product-wise sales revenue reports and category-wise inventory valuations.

---

## Architecture

```text
Client (Web Frontend / Postman)
   | HTTP                                          | WebSocket
   v                                               v
Express: cors > express.json > morgan           Socket.IO (Real-time Server)
   |                                               ^
   v                                               |
Routes > protect (JWT) > authorize (RBAC) > validateRequired
   |                                               |
   v                                               |
Controllers --- appEvents.emit(...) ---> appEvents.js
   |
   v
Mongoose Models (User, Category, Product, Cart, Order)
   |
   v
MongoDB
```

Controllers only validate business rules, mutate data, and emit a domain event (`orderPlaced`, `stockLow`, `orderStatusUpdated`). Side effects such as real-time WebSocket notifications and server-side logging run decoupled inside `src/events/appEvents.js`, so HTTP responses stay fast and cleanly separated from real-time transport logic.

---

## Tech Stack & Syllabus Alignment

| Layer / Concept | Technology / Implementation |
| :--- | :--- |
| **Runtime & Server** | Node.js, Express.js (`http.createServer` for Express + Socket.IO) |
| **Architecture** | Strict MVC (`models/`, `controllers/`, `routes/`, `middlewares/`, `events/`) |
| **Database & ODM** | MongoDB, Mongoose (Schemas, Validators, References, Indexes, Aggregations) |
| **Security & Auth** | `bcryptjs`, `jsonwebtoken` (Access + Refresh tokens), `dotenv`, RBAC |
| **Real-Time & Events** | Node.js core `events` (`EventEmitter`), `socket.io` |
| **Logging & Utilities** | `morgan`, `cors` |
| **Frontend Client** | Vanilla HTML5, CSS3 (Neo-Brutalist Pop UI), JavaScript (served statically from `/public`) |

---

## Project Folder Structure

```text
Capstone/
├── public/
│   └── index.html               # Role-routed web storefront & admin/seller dashboard
├── src/
│   ├── config/
│   │   └── db.js                # MongoDB connection setup
│   ├── controllers/
│   │   ├── authController.js    # Register, login, token refresh, logout, profile
│   │   ├── productController.js # Product & category CRUD, search, pagination
│   │   ├── cartController.js    # Customer shopping cart & server-side totals
│   │   ├── orderController.js   # Atomic checkout, rollback, order lifecycle
│   │   └── reportController.js  # MongoDB aggregation pipelines for analytics
│   ├── events/
│   │   └── appEvents.js         # EventEmitter bridge to Socket.IO broadcasts
│   ├── middlewares/
│   │   ├── authMiddleware.js    # JWT verification (protect) & RBAC (authorize)
│   │   ├── errorMiddleware.js   # Centralized 404 & Mongoose error handler
│   │   └── validateMiddleware.js# Request payload field validation
│   ├── models/
│   │   ├── User.js              # User schema, password hooks, role enum
│   │   ├── Category.js          # Product category schema
│   │   ├── Product.js           # Product schema with text & compound indexes
│   │   ├── Cart.js              # Customer cart schema
│   │   └── Order.js             # Order schema with price snapshots & indexes
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── productRoutes.js
│   │   ├── cartRoutes.js
│   │   ├── orderRoutes.js
│   │   └── reportRoutes.js
│   └── seed.js                  # Database seed script with sample data
├── .env.example                 # Template for environment variables
├── .gitignore
├── package.json
└── server.js                    # Application entry point
```

---

## Prerequisites

* **Node.js** (v18.0 or higher)
* **npm** (v9.0 or higher)
* **MongoDB** (Local Community Server running on port `27017` or a MongoDB Atlas URI)

---

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/subhambosw/krmu-web-dev-3-capstone.git
   cd krmu-web-dev-3-capstone
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```
   *(Update `MONGO_URI` and JWT secrets in `.env` if needed. Never commit `.env` to Git.)*

4. **Seed the database with sample users, categories, products, and orders:**
   ```bash
   npm run seed
   ```

5. **Start the server:**
   ```bash
   # Production mode
   npm start

   # Development mode (with nodemon)
   npm run dev
   ```

6. **Open the application:**
   Navigate to **`http://localhost:5000/`** in your browser.

---

## Environment Variables

Create a `.env` file in the root directory based on `.env.example`:

| Variable | Description | Default / Example |
| :--- | :--- | :--- |
| `PORT` | HTTP server port | `5000` |
| `MONGO_URI` | MongoDB connection string | `mongodb://127.0.0.1:27017/ecommerce_capstone` |
| `JWT_ACCESS_SECRET` | Secret key for signing short-lived access tokens | `super_secret_access_key_2026` |
| `JWT_REFRESH_SECRET` | Secret key for signing refresh tokens | `super_secret_refresh_key_2026` |
| `JWT_ACCESS_EXPIRES` | Access token expiration duration | `15m` |
| `JWT_REFRESH_EXPIRES` | Refresh token expiration duration | `7d` |
| `LOW_STOCK_THRESHOLD` | Stock count threshold for triggering real-time alerts | `5` |

---

## Database Seeding & Demo Credentials

Running `npm run seed` populates the database with 4 categories, 12 tech products (priced in `₹`), 2 historical orders, and 3 pre-configured user accounts:

| Role | Email | Password | Dashboard Access |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin@store.com` | `password123` | Full inventory, categories, all orders, analytics |
| **Seller** | `seller@store.com` | `password123` | Own products, restocking, assigned orders, analytics |
| **Customer** | `customer@store.com` | `password123` | Storefront, shopping cart, checkout, order history |

---

## REST API Documentation

All protected endpoints require the header: `Authorization: Bearer <accessToken>`

### 1. Authentication & Profile (`/api/auth`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new `customer` or `seller` account |
| `POST` | `/api/auth/login` | Public | Authenticate user and return access & refresh tokens |
| `POST` | `/api/auth/refresh` | Public | Issue a new access/refresh token pair |
| `POST` | `/api/auth/logout` | Protected | Invalidate stored refresh token |
| `GET` | `/api/auth/me` | Protected | Get current authenticated user profile |
| `PATCH` | `/api/auth/me` | Protected | Update display name |

### 2. Products & Categories (`/api/products`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/products/categories` | Public | Retrieve all product categories |
| `POST` | `/api/products/categories` | Admin | Create a new product category |
| `GET` | `/api/products` | Public | List products (`?search=`, `?category=`, `?minPrice=`, `?maxPrice=`, `?sort=`, `?page=`, `?limit=`) |
| `GET` | `/api/products/:id` | Public | Get single product details |
| `POST` | `/api/products` | Seller, Admin | Create a new product listing |
| `PATCH` | `/api/products/:id` | Seller (Owner), Admin | Update product details or restock inventory |
| `DELETE` | `/api/products/:id` | Seller (Owner), Admin | Delete a product listing |

### 3. Shopping Cart (`/api/cart`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/cart` | Customer | Retrieve current cart with server-calculated INR total |
| `POST` | `/api/cart` | Customer | Add item or increment quantity (`{ productId, quantity }`) |
| `DELETE` | `/api/cart/:productId` | Customer | Remove an item from the cart |

### 4. Orders (`/api/orders`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Customer | Validate cart, atomically deduct stock, and create order |
| `GET` | `/api/orders/my` | Customer | Retrieve logged-in customer's order history |
| `GET` | `/api/orders` | Seller, Admin | Retrieve all orders (filtered by seller ownership for sellers) |
| `PATCH` | `/api/orders/:id/status` | Customer (Cancel), Seller, Admin | Update order status (`Confirmed`, `Shipped`, `Delivered`, `Cancelled`) |

### 5. Analytics Reports (`/api/reports`)

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/reports/sales` | Seller, Admin | Aggregation pipeline: units sold, order count & revenue per product |
| `GET` | `/api/reports/inventory` | Seller, Admin | Aggregation pipeline: stock units, low-stock count & valuation per category |

---

## Real-Time Events (`EventEmitter` & `Socket.IO`)

1. **`orderPlaced` (`EventEmitter`)** $\rightarrow$ **`orderNotification` (`Socket.IO`):**
   * Emitted when a customer completes checkout; broadcasts order ID, status, and total amount to connected clients.
2. **`stockLow` (`EventEmitter`)** $\rightarrow$ **`lowStockAlert` (`Socket.IO`):**
   * Emitted automatically during checkout whenever an item's post-order stock drops to or below `LOW_STOCK_THRESHOLD` (`5` units).
3. **`orderStatusUpdated` (`EventEmitter`)** $\rightarrow$ **`orderNotification` (`Socket.IO`):**
   * Emitted whenever a seller/admin advances an order status or a customer cancels a pending order.

---

## Database Design & Indexes

* **Collections:** `users`, `categories`, `products`, `carts`, `orders`.
* **Indexes Implemented:**
  * `User`: Unique index on `email`.
  * `Category`: Unique index on `name`.
  * `Product`: Text index on `{ name: 'text', description: 'text' }` for keyword search.
  * `Product`: Compound index on `{ category: 1, price: 1 }` for filtered catalog sorting.
  * `Order`: Compound index on `{ customer: 1, createdAt: -1 }` for fast user order-history queries.

---

## Testing & Verification

The API can be verified using **Postman** or via the built-in web client at `http://localhost:5000/`:

* **200 / 201 Success:** Register/login, browse products, add to cart, place order, and view aggregation reports.
* **400 Validation & Business Rules:** Attempt checkout with an empty cart, missing `shippingAddress`, or order quantity exceeding available stock.
* **401 Unauthorized:** Access `/api/cart` or `/api/orders` without a valid `Bearer` token.
* **403 Forbidden (RBAC):** Attempt `POST /api/products` or `GET /api/reports/sales` using a `customer` token.
* **404 Not Found:** Request a non-existent route or invalid resource ID.