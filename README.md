# 🐊 Crocodile

**Snap, Strategize, Sabotage!**

A full-stack website for *Crocodile*, an original card game of skill, speed, memory and mischief. The site teaches the rules, introduces every card in the deck, and runs an online shop where visitors can browse merchandise, build a cart and place orders.

**Live site:** [crocodile-mk.netlify.app](https://crocodile-mk.netlify.app)

![Crocodile home page](screenshots/home.png)

---

## Overview

Crocodile started as a card game played in hostels across South-East Asia and was refined over years of play with friends. This project gives the game a home online. It has three parts:

- **Learn the game:** a step-by-step, multi-page "How to Play" guide covering setup, gameplay, calling "Croc", smackdowns, power cards and prohibited moves.
- **Meet the crocs:** an illustrated line-up of every card in the custom deck, with its value and role.
- **Shop:** a product catalogue backed by a PostgreSQL database. It supports colour and size variants, a cart that persists between visits, a multi-step checkout and order records.

The project began in 2023 as a static React + TypeScript site. In 2025 I extended it into a full-stack application with an Express REST API, a relational database and a separately deployed frontend and backend.

## Screenshots

**The Croc Shop:** products with colour and size options and image galleries

![The Croc Shop](screenshots/shop.png)

**The Line-Up:** every card in the custom deck, with its value and role

![The Line-Up of crocodile cards](screenshots/lineup.png)

## Features

**Frontend**
- Single-page app built with React 18 and TypeScript, with nested client-side routing (React Router v6)
- Responsive layouts with separate desktop and mobile navigation, written in modular Sass (partials, variables and mixins)
- Global cart state through the React Context API, saved to `localStorage` so the cart survives page reloads
- Product cards with colour and size selection, colour-specific image galleries and an image enlarge view
- Multi-step checkout (personal details → shipping → review) with per-step validation
- Contact form that stores messages in the database and shows a confirmation modal
- Images served from Cloudinary with automatic format, quality and size optimisation (`f_auto,q_auto,w_auto`) and lazy loading

**Backend**
- REST API built with Express 5
- PostgreSQL access through `node-postgres` connection pooling, with parameterised queries throughout
- Orders are written in a single database transaction (`BEGIN` / `COMMIT` / `ROLLBACK`): the customer, the order and its line items are all saved, or none of them are
- Order totals calculated on the server from database prices, with the cart validated before anything is written
- Product detail endpoint that collects images by colour and lists the available sizes for the frontend
- CORS allow-list for the local development and production origins
- Configured entirely through environment variables

## Tech stack

| Layer          | Technology                                                    |
| -------------- | ------------------------------------------------------------- |
| Frontend       | React 18, TypeScript, Vite, React Router v6, Sass, React Icons |
| Backend        | Node.js, Express 5, node-postgres (`pg`), cors, dotenv        |
| Database       | PostgreSQL                                                    |
| Image hosting  | Cloudinary                                                    |
| Hosting        | Netlify (frontend), Railway (API + PostgreSQL)                |
| Tooling        | ESLint, Yarn, Git / GitHub                                    |

## Architecture

```
┌──────────────────────────┐        HTTPS / JSON        ┌──────────────────────────┐
│  React SPA (Vite build)  │  ───────────────────────▶  │   Express REST API       │
│  Hosted on Netlify       │  ◀───────────────────────  │   Hosted on Railway      │
│                          │                            │                          │
│  • React Router          │                            │  /api/products           │
│  • Cart Context +        │                            │  /api/contact            │
│    localStorage          │                            │  /api/customer           │
└────────────┬─────────────┘                            │  /api/order              │
             │                                          └────────────┬─────────────┘
             │ product & card images                                 │ pg Pool (private network)
             ▼                                                       ▼
┌──────────────────────────┐                            ┌──────────────────────────┐
│       Cloudinary CDN     │                            │  PostgreSQL (Railway)    │
└──────────────────────────┘                            └──────────────────────────┘
```

## Project structure

```
crocodile/
├── backend/
│   ├── db/
│   │   ├── index.js          # PostgreSQL connection pool
│   │   ├── schema.sql        # Table definitions
│   │   └── seed.sql          # Products, images and variants
│   ├── routes/
│   │   ├── products.js       # GET all products / product details
│   │   ├── order.js          # POST order (transactional)
│   │   ├── customer.js       # POST customer
│   │   └── contact.js        # POST contact message
│   ├── server.js             # Express app, CORS, route mounting
│   └── package.json
│
├── screenshots/              # Images used in this README
│
└── frontend/
    ├── public/
    │   └── _redirects        # Netlify SPA fallback (all routes → index.html)
    ├── src/
    │   ├── components/       # Layout, Header, Desktop/Mobile nav, Footer, products
    │   ├── context/
    │   │   └── CartContext.tsx
    │   ├── pages/            # Home, About, Shop, Cart, Checkout, Lineup, Contact,
    │   │                     # and the nested How-To pages
    │   ├── styles/           # Sass partials (components/, pages/) → compiled css/
    │   ├── utils.ts          # API fetch helpers
    │   ├── App.tsx           # Route definitions
    │   └── main.tsx
    ├── vite.config.ts
    └── package.json
```

## API reference

Base URL: `VITE_API_BASE_URL` (in production, the Railway service URL).

| Method | Endpoint              | Description                                                                              |
| ------ | --------------------- | ---------------------------------------------------------------------------------------- |
| GET    | `/`                   | Health check                                                                             |
| GET    | `/api/products`       | List all products                                                                        |
| GET    | `/api/products/:id`   | One product, with images grouped by colour and its available colours and sizes           |
| POST   | `/api/order`          | Place an order. Body: `{ customerDetails, cart }`. Returns `{ orderId }`                 |
| POST   | `/api/customer`       | Create a customer record                                                                 |
| POST   | `/api/contact`        | Save a contact-form message. Body: `{ name, email, message }`                            |

Example response from `GET /api/products/3`:

```json
{
  "message": "Product details for product_id: 3",
  "data": {
    "id": 3,
    "title": "Crocodile Hoodie",
    "price": "49.95",
    "description": "A stylish Crocodile Hoodie, a signal to potential rivals of the billabong",
    "displayImage": "https://res.cloudinary.com/...",
    "images": { "Green": ["..."], "White": ["..."], "Black": ["..."] },
    "colors": ["Green", "White", "Black"],
    "sizes": ["Small", "Medium", "Large", "XL"]
  }
}
```

## Database schema

```
products ──┬──< product_images      (image_url, colour, is_display_image)
           ├──< product_variants    (colour, size, stock_quantity)
           └──< order_items >── orders >── customers

contact_messages                    (stand-alone)
```

- **products:** title, description, price, display image, stock
- **product_variants:** colour and size combinations for each product
- **product_images:** product images, optionally tied to a colour
- **customers:** contact and shipping details (email is unique)
- **orders:** customer, date, status (default `pending`) and total
- **order_items:** product, variant, quantity and the price at the time of purchase
- **contact_messages:** messages sent through the contact form

The full definitions are in [`backend/db/schema.sql`](backend/db/schema.sql), and sample catalogue data (cards, dealer token, hoodie, t-shirt, cap, beanie and play mat) is in [`backend/db/seed.sql`](backend/db/seed.sql).

## Running locally

### Prerequisites
- Node.js 18 or later
- Yarn (npm also works)
- A PostgreSQL database, either local or hosted

### 1. Clone the repository

```bash
git clone https://github.com/maxkatilius/crocodile.git
cd crocodile
```

### 2. Set up the database

```bash
psql "<your-connection-string>" -f backend/db/schema.sql
psql "<your-connection-string>" -f backend/db/seed.sql
```

### 3. Start the backend

```bash
cd backend
yarn install
```

Create `backend/.env` with either a connection string or individual connection settings:

```env
PORT=5000

# Option A: connection string
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Option B: individual settings
PGHOST=localhost
PGPORT=5432
PGDATABASE=crocodile
PGUSER=postgres
PGPASSWORD=yourpassword
```

```bash
yarn start            # http://localhost:5000
```

### 4. Start the frontend

```bash
cd frontend
yarn install
```

Create `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:5000
```

```bash
yarn dev              # http://localhost:5173
```

### Styles

Styles are written in Sass under `frontend/src/styles/` and compiled to `src/styles/css/main.css`, which the app imports. After changing any `.scss` file, recompile:

```bash
cd frontend
npx sass src/styles/main.scss src/styles/css/main.css --watch
```

### Other scripts (frontend)

| Command        | Description                                 |
| -------------- | ------------------------------------------- |
| `yarn build`   | Type-check with `tsc`, then build with Vite |
| `yarn preview` | Serve the production build locally          |
| `yarn lint`    | Run ESLint                                  |

## Deployment

The frontend and backend are deployed separately.

**Frontend: Netlify**
- Base directory: `frontend`, build command: `yarn build`, publish directory: `dist`
- `VITE_API_BASE_URL` is set in Netlify's environment settings and points at the Railway API
- `public/_redirects` sends every path to `index.html`, so deep links such as `/how-to/gameplay` work with client-side routing instead of returning a 404

**Backend and database: Railway**
- The Express service runs from the `backend` directory with `yarn start`. Railway provides `PORT`
- PostgreSQL is a Railway database service. The API connects to it over Railway's private network using the injected `PG*` / `DATABASE_URL` variables
- New frontend origins must be added to the CORS allow-list in `backend/server.js`

The project has also been deployed on Vercel and used Supabase for PostgreSQL. It later moved to Netlify and Railway.

## Technical highlights

- **Transactional order processing.** An order touches three tables: customers, orders and order_items. The route takes a dedicated client from the pool, wraps every write in a transaction and rolls back on any error, so a failed request never leaves a half-written order. Prices and totals come from the database, never from the request, so a modified cart can't change what an order costs. Returning customers are matched by email and reused.
- **Shaping data for the UI.** The product detail endpoint runs separate queries for the product, its images and its variants, then combines them into one shape the React components can use directly: images keyed by colour, plus the lists of colours and sizes.
- **Persistent cart through Context.** `CartProvider` keeps all `localStorage` handling in one place. Components only update cart state, and a load guard stops the empty starting state from overwriting a saved cart.
- **Deploying a split stack.** Hosting the frontend and backend on different platforms meant working through CORS configuration, environment-specific API URLs, SSL settings for the database connection and SPA routing on a static host.
- **Image performance.** Moving the card and product images from the build onto Cloudinary, with automatic format and size optimisation, made the build smaller and the image-heavy pages load faster.

## Roadmap

- [ ] Payment processing (e.g. Stripe Checkout)
- [ ] Reduce stock levels when orders are placed
- [ ] Input validation middleware (e.g. Zod)
- [ ] Automated tests (Vitest and React Testing Library on the frontend, Supertest for the API)
- [ ] Admin view for orders and contact messages

## Author

**Max Katilius**: [GitHub](https://github.com/maxkatilius)
