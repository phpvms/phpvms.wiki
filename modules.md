## Basic Scaffold Generation

To generate a module, run:

```bash
php artisan module:make {ModuleName}
```

Which generates the basic structure in the `/modules` folder.

By default, routes will be prefixed with `ModuleName`. So if it's called `Bidding`, then routes will start with `/bidding`. A `/bidding/admin` is also added by default, and can be disabled/removed by editing the `modules/{ModuleName}/Http/routes.php` file.

## Templating

Templates are placed in `modules/{ModuleName}/Resources/views`

## Listening to events

TODO