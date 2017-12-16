There are several options for installing on shared hosts, especially since *only* the `public` folder should be exposed

## Re-direct `public_html` to `phpvms/public`

*This requires SSH access*, and involves moving everything from your `public_html` folder into the `phpvms` folder, and then creating a symlink from `public_html` to `phpvms/public`.

1. Install phpvms parallel to your `public_html` folder. It should look something like this (typical on cPanel hosts)

```
/home
   phpvms
   public_html
   logs
```

Next login via SSH, and run these commands:

```bash
# First create a backup
cp -R public_html public_html_backup

# Move all the files to the phpvms directory
mv public_html/ phpvms/public/

# Remove the public_html and then create the symlink
rm -rf public_html
ln -s public_html phpvms/public
```

## Copying the `/public` folder contents

This is similar to above, however, this doesn't require SSH access, but does require some editing of files to point to the proper paths (edits will be made easier following some testing to make sure this works).

1. Place phpvms parallel to your `public_html` folder (as with the above step). 
2. Copy all of the contents of the `phpvms/public` folder to the folder you want (e.g, the root of `public_html`). 
3. Open the `index.php` file, and edit the two `require` commands, to point to the `phpvms` directory. For example, if your `phpvms` directory is next to `public_html`, and you copied the `phpvms/public/` contents into the root of `public_html`, the changes would look like (only changes shown)

```php
# Change line 13 to:
require __DIR__.'/../phpvms/bootstrap/autoload.php';

# Change line 18 to:
$app = require_once __DIR__.'/../phpvms/bootstrap/app.php';
```
Next, open the `phpvms/bootstrap/app.php`, and change these lines:

```php
$app->bind('path.public', function () {
    # This line needs to change to the folder the index.php lives in
    return __DIR__.'/../../public_html';
});
```

If you would rather use absolute paths, that is fine as well.