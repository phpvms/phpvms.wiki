There are several options for installing on shared hosts, especially since *only* the `public` folder should be exposed

## Method 1. Just upload it

You can just upload the files like normal, and then visit the installer as `yoursite.com/install` (or just go to `yoursite.com` and it'll redirect you go the installer)

## Method 2. Copying the `/public` folder contents

This is similar to above, however, this doesn't require SSH access, but does require some editing of files to point to the proper paths (edits will be made easier following some testing to make sure this works).

1. Place phpvms parallel to your `public_html` folder (as with the above step). 
2. Copy all of the contents of the `phpvms/public` folder to the folder you want (e.g, the root of `public_html`). 
3. Open the `index.php` file, and edit the two `require` commands, to point to the `phpvms` directory. For example, if your `phpvms` directory is next to `public_html`, and you copied the `phpvms/public/` contents into the root of `public_html`, the changes would look like (only changes shown)

```php
# Change line 13:
$path_to_phpvms_folder = __DIR__.'/../phpvms/';
```
Next, open the `phpvms/bootstrap/app.php`, and change the reverse path:

```php
$app->bind('path.public', function () {
    # This line needs to change to the folder the index.php lives in
    # Will be made as an option, so it doesn't get overwritten
    return __DIR__.'/../../public_html';
});
```

If you would rather use absolute paths, that is fine as well.