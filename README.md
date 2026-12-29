# Real Estate Application

A Laravel web application for publishing and browsing property listings. It supports brokers, agents, property seekers, and administrators, with English and Arabic localization.

The default branch is `development`.

## Features

- **Property listings:** browse properties and view details, including categories, property types, locations, facilities, and features.
- **Accounts:** registration, login, one-time-password verification, and account settings.
- **User dashboard:** manage properties, advertisements, and applications.
- **Brokers and agents:** public broker profiles, agent profiles, broker management of agents, and subscription plans.
- **Administration:** review properties and applications, and accept, reject, or delete properties.
- **Contact form:** a public form for sending contact messages.
- **Localization:** switch between English and Arabic.

## Tech stack

PHP 8.1+, Laravel 10, Blade, Laravel Sanctum, Spatie Media Library, Mailgun, Vonage notifications, MySQL.

## Getting started

**Prerequisites:** Git, PHP 8.1 or later, Composer, Node.js and npm, and MySQL.

```bash
git clone https://github.com/munthir100/real-estate-application.git
cd real-estate-application
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and set `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` in `.env`.

```bash
php artisan migrate --seed
npm install
npm run build
php artisan serve
```

Open [http://localhost:8000](http://localhost:8000).

Mail and notification features depend on the mail settings in `.env`. Some routes require a completed account before the user can manage listings or other dashboard records.

## Project structure

```text
.
├── app/
│   ├── Http/
│   │   ├── Controllers/       # Public pages, authentication, dashboard, and admin
│   │   └── Middleware/
│   └── Models/                # Properties, users, brokers, agents, plans, and locations
├── database/
│   ├── migrations/
│   └── seeders/
├── resources/
│   ├── lang/                  # Arabic translations
│   └── views/                 # Blade templates
├── routes/
│   ├── web.php                # Public, dashboard, and admin routes
│   ├── broker.php             # Broker and agent routes
│   └── api.php
├── schema.dot                 # Database schema diagram
└── requests.plantuml          # Request diagram
```

## Author

[Monzer Omer](https://github.com/munthir100)
