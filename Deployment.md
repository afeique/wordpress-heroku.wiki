## Deployment - Local

Before you begin, ensure you have installed the project dependencies locally:
```
composer install
```

If you want to test your WordPress instance locally, 
update the `.env` file in the directory root.

Specify your local development database using `CUSTOM_DB_URL`.

Cryptographically secure secrets can be generated using the [Roots.io WordPress salts generator](https://roots.io/salts.html).

```php
# DB Connection
CUSTOM_DB_URL=mysql://user:password@host:3306/databaseName

# WP Settings 
WP_ENV=development
WP_HOME=http://localhost
WP_SITEURL=${WP_HOME}/wp

# Generate your keys here: https://roots.io/salts.html
AUTH_KEY='generateme'
SECURE_AUTH_KEY='generateme'
LOGGED_IN_KEY='generateme'
NONCE_KEY='generateme'
AUTH_SALT='generateme'
SECURE_AUTH_SALT='generateme'
LOGGED_IN_SALT='generateme'
NONCE_SALT='generateme'
```

Now you can start a local webserver using the WordPress CLI Tool.

`php wp-cli.phar server --host=0.0.0.0 --port=80 --path=web`

## Deployment - Heroku - Manual
#### Deploy using Heroku CLI (suggested for customization)
If you want to deploy it yourself, please make sure that your environment
is installed and configured. 
Check out the wiki on [development environment setup](https://github.com/afeique/wordpress-heroku/wiki/Development-Environment-Setup).

--------

###### Creation
If you want to deploy to Heroku, you are required to use git as version-control-system (VCS).
Therefore you can clone this repository onto your local drive.
```bash
git clone https://github.com/PhilippHeuer/wordpress-heroku.git
```

Using the Heroku CLI, you can create a new application in the dashboard and link it to the git repository.
```bash
heroku create
Creating app... done, weird-name-12345
https://weird-name-12345.herokuapp.com/ | https://git.heroku.com/weird-name-12345.git
```

To link to an existing git repository, `cd` into the application repository root and run:
```bash
heroku git:remote -a APPNAME
```

--------

###### Heroku Configuration (Required)
Generate cryptographic secrets to make your WordPress installation more secure. Cryptographically secure values can be generated using the [Roots.io WordPress salts generator](https://roots.io/salts.html).

Set these as configuration values for your Heroku application. 
Remember, these settings only apply to your deployed (remote) Heroku environment. 
You will need to manually write values to `.env` for your local development environment.

```bash
heroku config:set AUTH_KEY='SECRET' -a APPNAME
heroku config:set SECURE_AUTH_KEY='SECRET' -a APPNAME
heroku config:set LOGGED_IN_KEY='SECRET' -a APPNAME
heroku config:set NONCE_KEY='SECRET' -a APPNAME
heroku config:set AUTH_SALT='SECRET' -a APPNAME
heroku config:set SECURE_AUTH_SALT='SECRET' -a APPNAME
heroku config:set LOGGED_IN_SALT='SECRET' -a APPNAME
heroku config:set NONCE_SALT='SECRET' -a APPNAME
```

You can also set these values manually using your application's Heroku Dashboard. 
* Navigate to Settings -> Reveal Config Vars.
* Add a new key for each secret with the corresponding salt.

--------

###### Heroku Database (Required)
You can use one of the following free Heroku database options:
**MariaDB**
```bash
heroku addons:create jawsdb-maria:kitefin
```
**JawsDB MySQL**
```bash
heroku addons:create jawsdb:kitefin
```
**ClearDB MySQL**
```bash
heroku addons:create cleardb:ignite
```

###### Non-Heroku Database (Optional)

To use your own private database, you'll need to manually provision your connection string in the `CUSTOM_DB_URL` environment variable.

```bash
heroku config:set CUSTOM_DB_URL='mysql://user:password@host:port/databaseName' -a APPNAME
```

To perform this step manually using you application's Heroku Dashboard:
* Navigate to Settings -> Reveal Config Vars.
* Create the `CUSTOM_DB_URL` key and provide a connection string in the following format:
```bash
mysql://user:password@host:port/databaseName
```

###### Addons

--------

###### SendGrid (Optional)
You need an extension to send emails, since Heroku doesn't support this by default.
Please be aware that you need to provide Heroku with your credit card information to use SendGrid.
This does not cause any costs, you can still use this addon free of charge!
```bash
heroku addons:create sendgrid:starter
```

--------

###### Worker (Optional)
You can improve performance by scheduling `wp-cron` instead of running it while a user waits for the site to load.

```bash
heroku addons:create scheduler:standard
heroku config:set DISABLE_WP_CRON='true'
heroku addons:open scheduler
```
The last command opens the scheduler configuration in your browser.
Create a new task with the following options:

| Option        | Value                 |
| ------------- |:-------------:        |
| Dyno Size     | Free                  |
| Frequency     | Every 10 minutes      |
| Command       | bin/cron/wordpress.sh |

--------

###### Persistent Storage (Optional)
The Heroku Filesystem is ephemeral, meaning all media uploads
are temporary and will eventually be erased. You'll need to configure persistent storage if you want to be able to permanently upload and store files.

**Amazon S3**
 
To use Amazon S3 for persistent storage, you'll need to provision your Amazon S3 credentials.
Navigate to the Heroku Dashboard -> App -> Settings -> Config vars.
Add a key with your Amazon S3 connection string:
```bash
AWS_S3_URL=s3://ACCESS_ID:ACCESS_SECRET@s3-REGION.amazonaws.com/bucketName
```

--------

###### Cache (Optional)
Redis caching can improve your application performance by x20 or even more.
It saves the results of sql queries in ram memory, therefore reducing loading times.

You only need to attach the Heroku Redis addon to your application.

```bash
$ heroku addons:create heroku-redis:hobby-dev
```

--------

###### Logging (Optional)
[Papertrail](https://elements.heroku.com/addons/papertrail) is an add-on providing hosted log aggregation and management, including real-time tail, search, and alerts on application and platform logs.

Adding log management to an application provides truly realtime app visibility, faster troubleshooting, elegant alerting optimized for Heroku, and painless archives.
Papertrail is accessible via Web browser, command-line client, and HTTP API.

```bash
$ heroku addons:create papertrail:choklad
```

--------

###### Deploy / Update
Now you can deploy your project to heroku (or when you update your application):
```bash
$ git push heroku master
```

--------

###### Open Application
Now you can open your app using the following command. This will open a new window in your browser.
```bash
$ heroku open
```

Congratulations, you have successfully installed WordPress on Heroku.
Please read the [wiki](https://github.com/afeique/wordpress-heroku/wiki) on how to customize your installation.
