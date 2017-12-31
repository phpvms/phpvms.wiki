## Recommended services

I recommend using a 3rd party service for sending email. They usually offer SMTP support, and great logging and analytics. The services I recommend and use:

* [Sparkpost](http://www.sparkpost.com) - Free up to 100k messages/month
* [Mailgun](http://www.mailgun.com) - Free, up to 10k messages/month


## Configuration
To configure email, in your `env.php` file, setup the following:

```
MAIL_DRIVER=smtp
MAIL_FROM_ADDRESS=[CHANGE]
MAIL_FROM_NAME="[CHANGE]"
MAIL_HOST=[ADDRESS]
MAIL_PORT=[PORT]
MAIL_ENCRYPTION=tls
MAIL_USERNAME=
MAIL_PASSWORD=
```