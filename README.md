# Tekno Nalar

Tekno Nalar is a Laravel application with a Vue 3 single-page frontend. Vite builds the frontend assets, and the default local database configuration uses SQLite.

## Requirements

- PHP 8.2 or newer with Composer
- Node.js and npm

## Local setup

From the project directory, install the PHP and JavaScript dependencies:

```sh
composer install
npm install
```

Create the local environment file and SQLite database, then generate the application key and run migrations:

```sh
cp .env.example .env
touch database/database.sqlite
php artisan key:generate
php artisan migrate
```

Start the Laravel development server and Vite in separate terminals:

```sh
php artisan serve
```

```sh
npm run dev
```

Open the URL printed by `php artisan serve` in a browser. To build frontend assets for deployment, run:

```sh
npm run build
```
