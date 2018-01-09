# general info

* [follow PSR1/PSR2 style guidelines](http://www.php-fig.org/psr/psr-2/)

## components

* roles and permissions generated using [entrust](https://github.com/Zizaco/entrust)

## code layout and generation

* all data access is done through a `Repository` pattern/layer, in `App\Repositories`
* all business logic/rules that touch multiple Repositories and/or Models go into `Service` classes - `App\Services`