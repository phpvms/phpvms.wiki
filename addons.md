how to create addons through laravel

## middleware
...

## providers listening to events

By default, all Laravel Eloquent models emit events when they are changed. These are all enabled. [See this page for details](https://laravel.com/docs/5.4/eloquent#events). These listeners can be placed in your custom service. Additionally, the following events are available.

* `pirep.submitted`
* `pirep.accepted`
* `pirep.rejected`
