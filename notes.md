
### wrap query for errors

```
try {
    $model->save();
} catch (\Illuminate\Database\QueryException $e) {
    print_r($e->getMessage());
}```