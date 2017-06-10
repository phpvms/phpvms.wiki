![](http://i.imgur.com/bMh1xn6.png)

## general info

* [follow PSR1/PSR2 style guidelines](http://www.php-fig.org/psr/psr-2/)
    * use `snake_case` instead of `camelCase`

## components

* basic CRUD and admin is generated using [InfyOm Laravel Generator](http://labs.infyom.com/laravelgenerator/)
* roles and permissions generated using [entrust](https://github.com/Zizaco/entrust)

## code layout and generation

* all data access is done through a `Repository` pattern/layer, in `App\Repositories`
* all business logic/rules that touch multiple Repositories and/or Models go into `Service` classes - `App\Services`

### laravel generator

Use the basic generator, but then make some changes

1. first generate using a model name: `php artisan infyom:scaffold {Model}`
2. Move newly generated CRUD controller from `App\Controllers\{Model}` to `App\Controllers\Admin`
3. Move the views from `resources/views/{model}` into `resources/views/admin/{model}`
    * modify the `@extends('layouts.app')` to `@extends('admin.app')` (if being put into the admin panel)