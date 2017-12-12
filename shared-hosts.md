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

## Creating a `www` subdomain