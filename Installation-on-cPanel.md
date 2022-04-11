## Server requirements
Sevit has a few server requirements to install on cPanel. Please make sure your server meets the following requirements before starting [installation](https://github.com/codewaft/sevit/wiki/Installation-on-cPanel#Installation).

- [Node.js](https://nodejs.org/en/download/) 16.14.2 or later
- [PHP](https://www.php.net/downloads.php) 8.0 or later with the following extensions enabled
  - BCMath
  - Ctype
  - cURL
  - DOM
  - Fileinfo
  - JSON
  - Mbstring
  - OpenSSL
  - PCRE
  - PDO
  - Tokenizer
  - XML
- [Composer](https://getcomposer.org/download/) v2.3.3 or later

## Installation
1. Download latest Sevit release from [Releases](https://github.com/codewaft/sevit/releases).
2. Log in to your cPanel account.
3. Upload the downloaded package to `public_html` using **File Manager** and extract it.
4. Change directory to `sevit`.
5. Copy example environment variable configuration file `.env.example` to `.env`.
6. Open `.env` file and configure following variables.
```sh
APP_URL=http://example.com # Host/domain name

APP_USER_USERNAME=admin # Sevit admin username
APP_USER_PASSWORD=password # Sevit admin password

DB_CONNECTION=mysql # Database connection: mysql, sqlite, pgsql or sqlsrv
DATABASE_URL= # Database url
DB_HOST=127.0.0.1 # Database host
DB_PORT=3306 # Database port
DB_DATABASE=sevit # Database name
DB_USERNAME=root # Database username
DB_PASSWORD= # Database password

TWILLIO_ACCOUNT_SID= # Twillio account SID
TWILLIO_AUTH_TOKEN= # Twillio account auth token
TWILLIO_PHONE_NUMBER= # Twillio phone number
```
7. Open **Terminal** and change directory to `sevit`.
8. Install backend dependencies using [Composer](https://getcomposer.org/download/) by running following command.
```sh
composer install --optimize-autoloader --no-dev
```
9. Generate application key by running following command.
```sh
php artisan key:generate
```
10. Setup database by running following command.
```sh
php artisan migrate:fresh --seed
```
11. Optimize configuration, route and view loading by running following command.
```sh
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
12.  Install the frontend dependencies using [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) by running following command.
```sh
npm install
```
13. Create a production ready build of frontend by running following command.
```sh
npm run prod
```
14.  Set a Cron job for every minutes to run `php artisan schedule:run` command from `sevit` directory.
```sh
* * * * * cd /path/to/sevit && php artisan schedule:run >> /dev/null 2>&1
```
15. Set document root to `public/` using `.htaccess`.
```apacheconf
<IfModule mod_rewrite.c>
  DirectoryIndex public/index.php
</IfModule>
```

Once the installation completed, you can go to your domain name and sign in using admin username (`APP_USER_USERNAME`) and password (`APP_USER_PASSWORD`) you set on `.env` file.
