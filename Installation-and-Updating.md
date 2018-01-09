# Installation

## Download

A full distribution, with all of the composer dependencies, is available at 
[the download site](http://phpvms.net/downloads)

The currently available tars are:

- [master branch](http://phpvms.net/downloads/phpvms-7.0.0-master.tar.gz) - currently
updated with every commit, can be regarded as "unstable"

## Requirements

- PHP 7.0+, extensions:
  - cURL
  - JSON
  - mbstring
  - openssl
  - pdo
  - tokenizer
- Database:
  - MySQL (or MySQL variant, including MariaDB, Percona)
  - SQLite (for testing)
  - Postgres is supported by Laravel but not enabled/tested for phpVMS, yet
- Apache or Nginx
- Redis (optional, for job queuing, various optimizations)

### VPS/Dedicated Hosts

If you have control over your server, the combination of nginx/php-fpm will offer you
the best performance, over using Apache. It's the combination I (@nabeelio) test with.
It will also be much more secure, seeing that only the `/public` directory is exposed.

Pointing the vhost to the `/public` directory is the best way to run on a host that you
control.

### Shared Hosting

While shared hosts are not ideal for numerous reasons (don't use free hosts, you'll have
a really bad time), it's still possible to run phpVMS. By just uploading the files, you
will be able to visit the site. Assuming your host is running Apache, the `.htaccess` file
should handle the URL rewriting. If you're unable to reach the installer (the first test
to see if it will work with your host), contact your host's support about `.htaccess`
support.

## Installation

Once you browse to the site, you will be given a link to the installer (`/install`) (Note: there
isn't a separate `install` folder). If the installation with the vhost and/or htaccess is working
correctly, you'll be able to see the installer. 

Follow the instructions to complete the install.

## Post-Installation Tasks

View the Configuration topics in the Wiki to see what needs to be setup. At a minimum, you need to configure:

- [Cron Jobs](Cron-Jobs)
- [Email](Email)

# Updating