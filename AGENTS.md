# AGENTS.md - Laravel E-Commerce Project

## Response Protocol (CRITICAL)

**ALWAYS respond by writing to `message.md` file. Never output text directly to the user.**

- Every response must be written to the file `message.md` at the project root
- After completing any task, write the result/response to `message.md`
- This applies to all interactions: questions, answers, code explanations, errors, etc.
- The `message.md` file should contain the complete response in the user's preferred language

## Project Overview

Laravel 12 e-commerce application using PHP 8.2+, Vite, and Tailwind CSS v4. Uses Pest for testing.

## Build/Lint/Test Commands

### Setup & Development
```bash
composer setup          # Full setup: install deps, generate key, migrate, npm install & build
composer dev            # Runs server, queue listener, and Vite concurrently
php artisan serve       # Start development server
npm run dev             # Start Vite dev server with hot reload
npm run build           # Build production assets
```

### Testing (Pest)
```bash
composer test                       # Run all tests (clears config first)
php artisan test                    # Run all tests via Artisan
php artisan test --filter=TestName  # Run specific test by name
php artisan test tests/Feature/ExampleTest.php  # Run single test file
php artisan test --parallel         # Run tests in parallel
vendor/bin/pest --filter="test_name"  # Run specific test with Pest
```

### Code Style (Laravel Pint)
```bash
./vendor/bin/pint              # Run Pint (auto-fixes code style)
./vendor/bin/pint --test       # Check style without modifying files
./vendor/bin/pint app/Models   # Fix specific directory
```

### Other Commands
```bash
php artisan config:clear       # Clear config cache
php artisan migrate:fresh --seed  # Reset database with seeders
php artisan route:list         # List all routes
```

## Code Style Guidelines

### PHP Formatting

- **Indentation**: 4 spaces (no tabs)
- **Line endings**: LF (Unix style)
- **Charset**: UTF-8
- **Final newline**: Required
- **Trailing whitespace**: Trim on save

### Imports & Namespaces

- Place namespace immediately after opening `<?php` tag
- One blank line between namespace and use statements
- Group imports: framework first, then application classes, alphabetically sorted
- Do not use `use` statements for classes in the same namespace

### Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `OrderController` |
| Methods/Properties/Variables | camelCase | `getUserById()` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRIES` |
| Database tables | snake_case (plural) | `order_items` |
| Model attributes | snake_case | `created_at` |
| Blade files | kebab-case | `user-profile.blade.php` |
| Route names | kebab-case | `user-profile.show` |

### Controllers

- Extend base `Controller` class
- Use resource controllers (`php artisan make:controller --resource`)
- Keep controllers thin - delegate logic to services
- Validate input using `$request->validate()`

### Models

- Place in `App\Models` namespace
- Use `$fillable` for mass assignment protection
- Define relationships as methods with return types
- Use `protected function casts(): array` for attribute casting

### Routes

- Define web routes in `routes/web.php`
- Use route names: `->name('products.show')`
- Use route model binding: `Route::get('/products/{product}', ...)`

### Views (Blade)

- Store in `resources/views`
- Use kebab-case for file names
- Use Blade components for reusable UI: `<x-component>`

### Error Handling

- Use `abort(404, 'Message')` for not found
- Use `Model::findOrFail($id)` to throw ModelNotFoundException
- Log errors: `Log::warning("Message", ['context' => $data])`
- Validation errors return automatically with 422 status

### Testing with Pest

```php
test('user can view products', function () {
    $product = Product::factory()->create();
    $response = $this->get('/products');
    $response->assertStatus(200)->assertSee($product->name);
});
```

## Frontend

- JavaScript entry: `resources/js/app.js` - use ES modules
- CSS entry: `resources/css/app.css` - Tailwind v4 utility classes
- Custom CSS variables in `@theme { }` block

## Project Structure

```
app/
├── Http/Controllers/    # Controllers
├── Models/              # Eloquent models
├── Providers/           # Service providers
config/                  # Configuration files
database/
├── factories/           # Model factories
├── migrations/          # Database migrations
├── seeders/             # Database seeders
resources/
├── css/                 # CSS files (Tailwind)
├── js/                  # JavaScript files
├── views/               # Blade templates
routes/
├── web.php              # Web routes
├── console.php          # Console commands
tests/
├── Feature/             # Feature tests
├── Unit/                # Unit tests
├── Pest.php             # Pest configuration
```

## Environment

- PHP: ^8.2 | Laravel: ^12.0 | Database: MySQL (SQLite in-memory for tests)
- Queue/Cache/Session driver: Database

## Important Notes

1. Run `composer test` before committing
2. Run `./vendor/bin/pint` to format code before committing
3. Tests use in-memory SQLite database
4. Never commit `.env` file or secrets
5. Run `php artisan config:clear` after changing config files