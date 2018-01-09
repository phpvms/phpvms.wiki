In order for some phpVMS features to work, including running the finances, cleaning old schedules, and other tasks, a cronjob needs to be setup.

## Script to call in cron:

You need to path to the `artisan` file that's in the root of the phpVMS install. Then, add a cronjob, that runs once a minute, for example:

```cron
* * * * * php /path/to/phpvms/artisan schedule:run >> /dev/null 2>&1
```


## Guides on setting up a cron job

- [Adding a cronjob in cPanel](https://help.fasthosts.co.uk/app/answers/detail/a_id/2198/~/setting-up-cron-jobs-in-cpanel)
- [Adding a cronjob on Linux](https://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/)