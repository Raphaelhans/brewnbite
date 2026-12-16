# Brew & Bite

A web-based cafe system. Customers browse the menu, order, and top up their balance online. Employees manage menu items, recipes and ingredients. Admins manage master data, users, stock and sales reports.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwindcss&logoColor=white)
![Midtrans](https://img.shields.io/badge/Midtrans-Sandbox-002855)

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Data model](#data-model)
- [Getting started](#getting-started)
- [Demo accounts](#demo-accounts)
- [Project structure](#project-structure)
- [Roadmap](#roadmap)
- [Team](#team)

## Features

The app has three roles. Each role logs in at the same page and is redirected to its own area.

### Customer

- Register and log in, edit profile and profile picture
- Home page with the current weather in Surabaya (OpenWeatherMap) and top headlines (NewsAPI)
- Browse the menu by category and subcategory, with search and a detail page for each item
- Beverage options: temperature (hot or cold) and size (small, medium, large), priced through add-ons
- Cart with quantity controls; identical items are merged
- Checkout summary with a membership discount and an optional promo, each with its own rules (minimum transaction, maximum discount)
- Order history
- Balance top-up through Midtrans Snap
- Membership tier based on total spending: Bronze, Silver (Rp 50,000), Gold (Rp 100,000), Diamond (Rp 200,000)

### Employee

- Dashboard with menu and ingredient overview
- Create, edit and delete menu items
- Define a recipe per menu item (which ingredients, how much of each)
- Create, edit and delete ingredients, and view inventory
- View all customer orders
- Menu stock is calculated automatically from ingredient stock and recipes

### Admin

- Dashboard: top 5 best sellers, 5 lowest-stock ingredients, top 5 spenders, monthly sales chart with month-over-month change
- Reports: sales per month, best sellers with revenue, top spenders, customer ratings
- Master data with activate and deactivate: products, categories, subcategories, ingredients, add-ons, promos
- User management: edit, activate, suspend, and add employees
- Restock: records each purchase with quantity and price per item
- Production: converts ingredients into menu stock according to the recipe, and refuses when ingredients are short

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.2, Laravel 11 |
| Database | MySQL (MariaDB 10.4) |
| Frontend | Blade, Tailwind CSS, Bootstrap 5, Flowbite, Vite |
| Admin UI | AdminLTE 3.2, DataTables, Chart.js |
| Payments | Midtrans Snap (`midtrans/midtrans-php`), sandbox mode |
| External APIs | OpenWeatherMap, NewsAPI |
| Tooling | Composer, npm, PHPUnit, Git |

## Data model

```mermaid
erDiagram
    USERS ||--o{ HTRANS : places
    USERS ||--o{ TOPUPS : makes
    USERS ||--o{ RATINGS : writes
    PROMOS ||--o{ HTRANS : "applied to"
    HTRANS ||--|{ DTRANS : contains
    PRODUCTS ||--o{ DTRANS : "sold as"
    DTRANS ||--o{ DADDONS : has
    ADDONS ||--o{ DADDONS : "used in"
    DTRANS ||--o{ RATINGS : "rated from"
    CATEGORIES ||--o{ SUBCATEGORIES : has
    CATEGORIES ||--o{ PRODUCTS : groups
    SUBCATEGORIES ||--o{ PRODUCTS : groups
    CATEGORIES ||--o{ ADDONS : "offered for"
    PRODUCTS ||--o{ RECIPES : "made from"
    INGREDIENTS ||--o{ RECIPES : "used in"
    INGREDIENTS ||--o{ PROCUREMENTS : "restocked by"
    PRODUCTS ||--o{ PRODUCTIONS : "produced in"
    PRODUCTS ||--o{ RATINGS : receives
```

`htrans` is the order header and `dtrans` holds its line items. Most master tables use soft deletes, so deactivated records stay available for reports and history.

## Getting started

### Requirements

- PHP 8.2 or newer with the usual Laravel extensions
- Composer
- MySQL or MariaDB
- Node.js (optional, only if you want to build assets with Vite)

### Installation

```bash
git clone https://github.com/Raphaelhans/brewnbite.git
cd brewnbite/BrewnBite

composer install
cp .env.example .env
php artisan key:generate
```

### Configuration

Open `.env` and switch the database from SQLite to MySQL:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db_brewnbite
DB_USERNAME=root
DB_PASSWORD=
```

Add your Midtrans sandbox credentials. These variables are read by `config/midtrans.php`:

```env
MIDTRANS_SERVER_KEY=your_sandbox_server_key
MIDTRANS_IS_PRODUCTION=false
MIDTRANS_IS_SANITIZED=true
MIDTRANS_IS_3DS=true
```

The Midtrans client key is set in `resources/views/user/payment.blade.php`.

The OpenWeatherMap key is set in `UserController::index()` and the NewsAPI key in `NewsController`. Replace both with your own keys.

### Database

Create an empty database named `db_brewnbite`, then run:

```bash
php artisan migrate:fresh --seed
php artisan storage:link
```

If you prefer, you can import `db_brewnbite.sql` instead of running the migrations.

The seeders add sample users, 3 categories, 9 subcategories, 43 menu items, 20 ingredients, recipes, 5 promos, 5 add-ons and sample transactions.

### Run

```bash
php artisan serve
```

Open http://127.0.0.1:8000. It redirects to the login page.

## Demo accounts

Created by the seeders. For local development only.

| Role | Email | Password |
|---|---|---|
| Customer | merry@gmail.com | merry |
| Employee | raphael@gmail.com | password |
| Admin | darren@gmail.com | password |

## Project structure

```
brewnbite/
  README.md
  BrewnBite/
    app/
      Http/Controllers/    Auth, User (customer), Employee, Admin, News
      Http/Middleware/     Role checks
      Models/              Eloquent models (Product, Htrans, Dtrans, Recipe, ...)
    config/midtrans.php    Midtrans settings
    database/
      migrations/          Table definitions
      seeders/             Sample data
    db_brewnbite.sql       Database dump
    resources/views/
      user/                Customer pages
      employee/            Employee pages
      admin/               Admin pages
    routes/web.php         All routes
```

## Roadmap

- [ ] Submit ratings from the order history page (the rating form is in place, the endpoint is not)
- [ ] Promo redemption from the promo page
- [ ] Deduct balance and menu stock at checkout
- [ ] Credit top-ups only after Midtrans confirms the payment through its notification
- [ ] Apply role middleware to customer and employee routes, and make the admin check match the integer role values
- [ ] Move API keys into `.env`
- [ ] Automated tests

## Team

| Contributor | Main areas |
|---|---|
| [Raphaelhans](https://github.com/Raphaelhans) | Employee features: menu, recipes, inventory |
| Darren Cahya Wijaya | Admin master data, user management, profile pictures |
| Kyora02 | Role-based login, menu display and search, cart |
| [Merry Febyanti](https://github.com/merryfeby) | Customer UI, API Intergration, Midtrans top-up, weather and news integration, order history |

## Acknowledgements

[Laravel](https://laravel.com), [AdminLTE](https://adminlte.io), [Flowbite](https://flowbite.com), [Midtrans](https://midtrans.com), [OpenWeatherMap](https://openweathermap.org), [NewsAPI](https://newsapi.org)
