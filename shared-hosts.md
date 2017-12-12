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

```bash
# steps
```

## Creating a `www` subdomain