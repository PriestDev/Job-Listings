# Job Listings

A Laravel 12 job board for browsing vacancies and managing job posts. Visitors can search titles, descriptions and tags, or select a tag to narrow the results. Signed-in users can post a vacancy with a company logo and manage their listings.

## Run locally with SQLite

Use PHP 8.2 or later with PDO SQLite, Composer and a fresh checkout. Run these commands from the project root.

```sh
composer install
php -r "if (!file_exists('.env')) copy('.env.example', '.env');"
php artisan key:generate
php -r "if (!file_exists('database/database.sqlite')) touch('database/database.sqlite');"
php artisan migrate
php artisan storage:link
php artisan serve
```

Open [localhost:8000](http://localhost:8000). The example environment uses SQLite. If you already have an `.env`, check its database settings before migrating.

For sample data, run `php artisan db:seed` once on a fresh local database. The [seeder](database/seeders/DatabaseSeeder.php) creates a user with six listings, enough to fill the first page.

## Try the main workflow

1. Register at `/register` and open `/listings/create`.
2. Add a vacancy with a distinctive tag and a test logo.
3. Search for the vacancy from the homepage and select its tag.
4. Open `/listings/manage`, edit the title and check that it changes on the detail page.

If uploads do not appear, check the `public/storage` link. The [Blade layout](resources/views/components/layout.blade.php) loads Tailwind from a CDN.

## Development

- [Web routes](routes/web.php) define the browser URLs and authentication requirements.
- [ListingsController](app/Http/Controllers/ListingsController.php) handles pagination, uploads and edits. [Listing](app/Models/Listing.php) defines search and tag filtering.
- [Listing templates](resources/views/listings/) render the forms, results and detail pages.

Use `php artisan test` for the test suite. To work on the Vite assets, install Node.js and run `npm install`, then `npm run dev` or `npm run build`.
