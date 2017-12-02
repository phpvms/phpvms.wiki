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

Available events from the main app are listed in the [app/Events](/nabeelio/phpvms/tree/master/app/Events) directory. Subscribing to events follows the [Laravel Events](https://laravel.com/docs/5.5/events#event-subscribers) format. Create the event listener in your `$MODULE\Listeners` folder (e.g, `PirepAcceptedListener`), and then register it in your `$MODULE\Providers\EventServiceProvider` folder, in the `$listen` section, like:

```php
protected $listen = [
    'App\Events\PirepAccepted' => [
        'Modules\Sample\Listeners\PirepAcceptedListener',
    ],
];
```
To see the data passed, just look in the Event class.