# Farmers Marketplace API

The backend for an Android app that connects farmers with buyers in Pakistan. Farmers list crops, buyers send offers or buy directly, and everyone can check daily mandi (market) rates.

**Live API:** https://farmers-marketplace-api.onrender.com · **Android app:** [Kisan Bazaar](https://github.com/Yaqoob-Samoon/farmers-marketplace-app) ([download the APK](https://github.com/Yaqoob-Samoon/farmers-marketplace-app/releases/latest))

> Hosted on Render's free plan, which sleeps when idle, so the first request can take up to a minute.

## Features

- **Listings:** farmers add, edit and delete crops, with photos stored on Cloudinary
- **Offers:** buyers bid on a crop and farmers accept or reject; accepting creates an order
- **Buy now:** stock is checked and reduced inside a PostgreSQL transaction with `SELECT ... FOR UPDATE`, so two buyers can't buy the same stock
- **Mandi rates:** a daily job at 8:00 AM scrapes prices from [amis.pk](http://www.amis.pk) with Cheerio
- **Weather advice:** live weather turned into simple farming tips, such as when not to spray or harvest
- **Ratings and notifications:** buyers rate farmers after a purchase, and users are notified about offers and orders
- **Access control:** JWT login with separate farmer and buyer permissions

## Tech stack

Node.js, Express · PostgreSQL (Neon) · JWT, bcrypt · Cloudinary, Multer · Cheerio, node-cron · OpenWeatherMap

## API

| Method | Route | Access |
| --- | --- | --- |
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public |
| GET, PUT | `/api/auth/profile` | Logged in |
| GET | `/api/crops` | Public |
| GET | `/api/crops/my-crops` | Farmer |
| POST | `/api/crops` | Farmer |
| PUT, DELETE | `/api/crops/:id` | Farmer |
| POST | `/api/offers` | Buyer |
| GET | `/api/offers/sent` | Buyer |
| GET | `/api/offers/received` | Farmer |
| PUT | `/api/offers/:id/status` | Farmer |
| POST | `/api/transactions/buy-now` | Buyer |
| GET | `/api/transactions/my-orders` | Buyer |
| GET | `/api/transactions/my-sales` | Farmer |
| PUT | `/api/transactions/:id/status` | Logged in |
| POST | `/api/ratings` | Logged in |
| GET | `/api/notifications` | Logged in |
| PUT | `/api/notifications/mark-read` | Logged in |
| GET | `/api/mandi?category=Fruits` | Public |
| GET | `/api/weather?city=Karachi` | Public |

Send the token as `Authorization: Bearer <token>`.

## Run it

You need Node.js and a PostgreSQL database that accepts SSL, such as [Neon](https://neon.tech).

```bash
git clone https://github.com/Yaqoob-Samoon/farmers-marketplace-backend.git
cd farmers-marketplace-backend
cp .env.example .env      # then fill in your values
npm install
npm run dev
```

The database needs these tables: `users`, `farmer_listings`, `offers`, `transactions`, `ratings`, `notifications` and `mandi_rates`. A schema file is not included yet.

## Project structure

```text
src/
  routes/        URL definitions
  controllers/   request handling
  models/        SQL queries
  middleware/    JWT, roles and image upload
  services/      mandi rate scraper
  config/        database and Cloudinary
```

## Author

**Yaqoob Samoon** · [GitHub](https://github.com/Yaqoob-Samoon) · [LinkedIn](https://www.linkedin.com/in/yaqoob-samoon-2a981a265/)
