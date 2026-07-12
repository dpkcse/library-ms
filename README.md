# Library Management System

This repository is a Laravel 8 application with a React 17 frontend bundled by Laravel Mix 6.

## Verified local setup

### Backend

Required runtime:

- PHP 8.2.x
- Composer 2.9.x
- MySQL-compatible database
- PHP extensions: `bcmath`, `ctype`, `curl`, `dom`, `fileinfo`, `gd`, `intl`, `json`, `mbstring`, `openssl`, `pdo`, `pdo_mysql`, `sodium`, `tokenizer`, `xml`, and `zip`

Install dependencies:

```bash
composer install
```

Create a local environment file only if one does not already exist:

```bash
cp .env.example .env
php artisan key:generate
```

Then configure database, mail, filesystem, Stripe, and application URL values in `.env` for the target environment.

Useful validation commands:

```bash
composer validate
composer check-platform-reqs
php artisan package:discover
php artisan optimize:clear
php artisan about
php artisan route:list
```

### Frontend

Required runtime:

- Node.js/npm compatible with the committed `package-lock.json`

Install and build:

```bash
npm install
npm run production
```

The frontend entry point is `resources/lms/src/index.js`, compiled to `public/js/app.js` by `webpack.mix.js`.

## Architecture notes

- Laravel 8 backend/API with Sanctum-protected API routes and JWT-related model compatibility methods.
- React 17 single-page frontend integrated into Laravel and compiled with Laravel Mix, not Vite.
- API clients live under `resources/lms/src/**/config` and use the root URL from `resources/lms/src/config/apiConfig.js`.
- Database defaults to MySQL in `config/database.php` and `.env.example`.

## Environment notes

Do not commit `.env`, `vendor`, `node_modules`, generated caches, or local logs. If `composer check-platform-reqs` reports `ext-sodium` missing, enable/install the Sodium PHP extension in the active PHP CLI `php.ini`; do not bypass it with `--ignore-platform-reqs`.
