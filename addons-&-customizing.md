how to create addons through laravel

# skinning and templates

// to do

# modifying and augmenting core behavior

## app services

You can modify core behavior by using Laravel's built-in [service providers](https://laravel.com/docs/5.4/providers)

## controllers/features

// to do: file naming/placement

## providers listening to events

By default, all Laravel Eloquent models emit events when they are changed. These are all enabled. [See this page for details](https://laravel.com/docs/5.4/eloquent#events). You can listen for things like a PIREP being submitted by  These listeners can be placed in your custom service.

// to do: custom events

## naming conventions

Follow these naming conventions to ensure that when Laravel/phpVMS is updated, your custom services/controllers will not be overwritten
