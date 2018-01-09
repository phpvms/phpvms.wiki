At the moment, navigation data can only be imported from the command line, because of the size of the files and the amount of time and processing power they require to parse. An importer in the admin panel will eventually be made available.

To import navdata, from your Navigraph's `navdata_native_*.zip` file, place the files, `WPNAVFIX.txt` and `WPNAVAID.txt`, into your `storage/navdata` folder. Next, run:

```bash
php artisan phpvms:navdata
```

That will wipe and rewrite the navigation database.