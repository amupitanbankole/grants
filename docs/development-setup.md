# Local Development Setup (Windows + XAMPP)

## Requirements

- PHP 8.3 or later (PHP 8.4 is suitable for Laravel 13).
- Composer 2.
- MySQL 8.0+.
- Git.
- Node.js LTS only when frontend asset compilation is needed.

Important: the PHP executable used by CMD may differ from the PHP version bundled with XAMPP. Run where php and php -v. Use the PHP 8.4 executable explicitly if CMD resolves to an older XAMPP PHP.

## First-time setup

1. Clone the repository and check out feature/module-1-foundation.
2. Scaffold Laravel 13 into a temporary sibling folder, then copy its files into the cloned repository without overwriting the repository README or docs. Keep the existing .git directory.
3. Install dependencies with Composer.
4. Create a MySQL database named global_funding_platform using utf8mb4.
5. Copy .env.example to .env, set the database connection, then generate the application key.
6. Run migrations and the test suite.
7. Start the local development server using the same PHP 8.4 executable.

Example commands (adjust the PHP path only if yours differs):

    cd C:\xampp\htdocs
    git clone https://github.com/amupitanbankole/grants.git
    cd grants
    git switch feature/module-1-foundation

    cd ..
    composer create-project laravel/laravel grants-laravel-temp "^13.0"
    robocopy grants-laravel-temp grants /E /XD .git docs /XF README.md
    rmdir /S /Q grants-laravel-temp

    cd grants
    composer install
    copy .env.example .env

If Composer uses the wrong PHP version, run Composer with the PHP 8.4 executable or update PATH for this terminal session. Do not downgrade the project to match an old XAMPP PHP runtime.

## Database

Create the database in phpMyAdmin or MySQL:

    CREATE DATABASE global_funding_platform
      CHARACTER SET utf8mb4
      COLLATE utf8mb4_unicode_ci;

Set these values in .env:

    APP_NAME="Global Funding Platform"
    APP_ENV=local
    APP_DEBUG=true
    APP_URL=http://127.0.0.1:8000

    DB_CONNECTION=mysql
    DB_HOST=127.0.0.1
    DB_PORT=3306
    DB_DATABASE=global_funding_platform
    DB_USERNAME=root
    DB_PASSWORD=

Use the actual MySQL username/password configured on the machine. Prefer a dedicated non-root database user for shared or production environments.

## Verify

    php artisan key:generate
    php artisan migrate
    php artisan test
    php artisan about
    php artisan serve

Open http://127.0.0.1:8000.

## XAMPP note

For Module 1, use php artisan serve with PHP 8.4 and XAMPP's MySQL service. This avoids accidentally serving the application through an older PHP version bundled with XAMPP. Later, if Apache hosting is required, point Apache at a supported PHP runtime and configure the Laravel document root to the project's public directory only.

Never commit .env, credentials, private applicant documents, logs, or database dumps containing personal information.
