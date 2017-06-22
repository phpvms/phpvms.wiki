
### wrap query for errors

```php
try {
    $model->save();
} catch (\Illuminate\Database\QueryException $e) {
    print_r($e->getMessage());
}
```