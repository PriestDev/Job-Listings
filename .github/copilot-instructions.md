# Laravel Job Listing Project - AI Coding Instructions

## Architecture Overview
This is a Laravel 12 application following standard MVC architecture:
- **Backend**: PHP 8.2+ with Laravel framework, Eloquent ORM for database interactions
- **Frontend**: Blade templates with Tailwind CSS v4, compiled via Vite
- **Database**: MySQL/PostgreSQL with migrations and seeders
- **Queue System**: Built-in Laravel queues for background jobs

## Key Directories & Files
- `app/Models/` - Eloquent models (e.g., `User.php`)
- `routes/web.php` - Web routes (e.g., `Route::get('/', function () { return view('welcome'); });`)
- `resources/views/` - Blade templates (e.g., `welcome.blade.php`)
- `database/migrations/` - Schema changes (e.g., `create_jobs_table.php` for queue system)
- `app/Http/Controllers/` - Controllers (extend abstract `Controller` class)

## Development Workflow
- **Setup**: Run `composer run setup` (installs deps, generates key, migrates DB, builds assets)
- **Development**: Use `composer run dev` for concurrent server, queue worker, logs, and Vite dev server
- **Testing**: Run `composer run test` to clear config cache and execute PHPUnit tests
- **Assets**: Vite compiles `resources/css/app.css` and `resources/js/app.js` to `public/build/`

## Coding Patterns
- **Models**: Use Eloquent with traits like `HasFactory`, `Notifiable`; define `$fillable`, `$hidden`, `$casts`
- **Routes**: Define in `routes/web.php` using `Route::` facade (e.g., `Route::get('/jobs', [JobController::class, 'index'])`)
- **Controllers**: Extend `App\Http\Controllers\Controller`; inject dependencies via constructor
- **Views**: Use Blade syntax (`@extends`, `@section`, `@yield`); Vite directive `@vite(['resources/css/app.css', 'resources/js/app.js'])`
- **Migrations**: Use `Schema::create()` with Blueprint closures (e.g., `$table->id(); $table->string('title');`)
- **Testing**: PHPUnit in `tests/`; use `RefreshDatabase` trait for DB tests

## Conventions
- PSR-4 autoloading: `App\` namespace maps to `app/`
- Environment config in `.env` (copy from `.env.example`)
- Artisan commands for scaffolding: `php artisan make:model Job -mcr` (model, migration, controller, resource)
- Queue jobs extend `App\Jobs\Job` class
- Use Laravel's built-in authentication (`@auth` Blade directive)

## Dependencies
- **PHP**: Laravel 12, Tinker, Pint (code style), Sail (Docker)
- **JS**: Vite, Tailwind CSS v4, Axios
- **Testing**: PHPUnit, Mockery
- **Dev Tools**: Concurrently for multi-process dev server

## Common Commands
- `php artisan migrate` - Run migrations
- `php artisan queue:work` - Process queue jobs
- `npm run build` - Production asset build
- `php artisan test` - Run tests