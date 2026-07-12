# Library Management System

This repository contains a Laravel 8 backend with a React 17 single-page frontend compiled through Laravel Mix 6.

## Current Compatibility Status

Target development environment:

* PHP 8.2.x
* Composer 2.9.x
* MySQL or MariaDB-compatible database
* Node.js LTS compatible with the committed frontend dependencies
* npm compatible with the committed `package-lock.json`

> Important: The repository should not be considered fully verified until Composer installation, Laravel boot, clean npm installation, frontend production build, and available tests all pass in the target environment.

## Project Architecture

* Laravel 8 backend and API
* React 17 frontend
* Laravel Mix 6 and Webpack
* Laravel Sanctum-protected API routes
* MySQL-compatible database
* Frontend source entry:
  `resources/lms/src/index.js`
* Compiled frontend asset:
  `public/js/app.js`
* Laravel Mix configuration:
  `webpack.mix.js`
* Frontend API configuration:
  `resources/lms/src/config/apiConfig.js`

This project uses Laravel Mix, not Vite.

## Backend Requirements

Required PHP version:

```text
PHP 8.2.x
```

Required Composer version:

```text
Composer 2.9.x
```

Required PHP extensions:

```text
bcmath
ctype
curl
dom
fileinfo
gd
intl
json
mbstring
openssl
pdo
pdo_mysql
sodium
tokenizer
xml
zip
```

Check the active PHP installation:

```bash
php -v
php --ini
php -m
composer --version
```

Check Sodium specifically:

```bash
php -r "var_dump(extension_loaded('sodium'));"
php -r "var_dump(function_exists('sodium_crypto_sign_keypair'));"
```

On Windows, also verify which PHP executable is active:

```powershell
where.exe php
php --ini
php -m | findstr /I sodium
```

Do not bypass missing PHP extensions with:

```bash
composer install --ignore-platform-reqs
```

Missing extensions must be enabled or installed in the active PHP CLI environment.

## Backend Installation

Install Composer dependencies:

```bash
composer install
```

Validate Composer configuration and platform requirements:

```bash
composer validate --strict
composer check-platform-reqs
```

If Composer reports that locked packages do not support PHP 8.2, do not delete `composer.lock` or run an unrestricted full update immediately.

First identify the blocker:

```bash
composer why-not php 8.2.12
composer prohibits php 8.2.12
```

Then perform only the required targeted dependency update.

## Environment Configuration

Create `.env` only when it does not already exist:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Generate the application key only for a newly created local `.env`:

```bash
php artisan key:generate
```

Configure the required values in `.env`, including:

* Application URL
* Database connection
* Mail configuration
* Filesystem configuration
* Session and cache settings
* Third-party credentials used by enabled application modules

Do not overwrite an existing `.env`.

Do not commit real credentials, tokens, API keys, or database passwords.

## Laravel Validation

After Composer installation succeeds, run:

```bash
php artisan --version
php artisan package:discover
php artisan optimize:clear
php artisan about
php artisan route:list
```

Check migration status without deleting existing data:

```bash
php artisan migrate:status
```

Do not run destructive commands against an existing or unknown database:

```bash
php artisan migrate:fresh
php artisan db:wipe
php artisan migrate:reset
```

## Backend Tests

Run the test command supported by the repository:

```bash
php artisan test
```

Or, when applicable:

```bash
vendor/bin/phpunit
```

A failed test must be reviewed before modifying application behavior or test expectations.

## Frontend Requirements

Use a supported Node.js LTS version compatible with Laravel Mix 6, React 17, Webpack, and the committed lock file.

Check the active versions:

```bash
node -v
npm -v
```

Do not assume that the latest Node.js and npm versions are automatically compatible with this legacy dependency stack.

If the repository includes `.nvmrc`, `.node-version`, or a `package.json` `engines` section, use the specified version.

## Frontend Installation

For reproducible installation with the committed lock file, prefer:

```bash
npm ci
```

If the lock file is being intentionally regenerated during dependency maintenance, use:

```bash
npm install
```

Do not use the following as permanent dependency fixes:

```bash
npm install --force
npm install --legacy-peer-deps
```

Any peer dependency conflict must be identified and resolved at the package level.

## Frontend Build

Build the production frontend:

```bash
npm run build
```

The `build` script delegates to the Laravel Mix production build command.

The equivalent existing command is:

```bash
npm run production
```

The expected compiled output includes:

```text
public/js/app.js
```

## Clean Frontend Verification

To verify that the frontend can be reproduced from the committed lock file:

```bash
rm -rf node_modules
npm cache verify
npm ci
npm run build
```

On Windows PowerShell:

```powershell
Remove-Item -Recurse -Force node_modules -ErrorAction SilentlyContinue
npm cache verify
npm ci
npm run build
```

A build performed only with an old existing `node_modules` directory is not considered a clean reproducible verification.

## Registry and Proxy Troubleshooting

If Composer or npm returns HTTP 403, inspect the active registry and proxy configuration.

Composer:

```bash
composer config --global --list
composer config --list
```

npm:

```bash
npm config get registry
npm config list
```

Environment proxy values:

```bash
env | grep -Ei "proxy|npm|composer|packagist"
```

Do not commit authentication tokens or replace official registries with unknown third-party mirrors.

## Recommended Verification Checklist

Before considering the local setup ready, confirm:

* `composer install` succeeds
* `composer validate --strict` succeeds
* `composer check-platform-reqs` succeeds
* No package prohibits PHP 8.2
* Sodium is available in the active PHP CLI
* `php artisan package:discover` succeeds
* `php artisan about` succeeds
* `php artisan route:list` succeeds
* Available backend tests have run
* Clean `npm ci` succeeds
* `npm run build` succeeds
* The Laravel application loads
* The React application loads
* Authentication and API requests work
* Database configuration is valid

## Repository Safety

Do not commit:

```text
.env
vendor/
node_modules/
storage/logs/*
bootstrap/cache/*
local database dumps
API keys
access tokens
private credentials
```

Only intentional source code, configuration templates, dependency lock files, tests, and documentation changes should be committed.
