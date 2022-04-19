## Server requirements
Sevit has a few server requirements. Please make sure your server meets the following requirements before starting [installation](https://github.com/codewaft/sevit/wiki/Installation-on-dedicated-server#Installation).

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
- [Cron](https://en.wikipedia.org/wiki/Cron)
- A database: [MySQL](https://www.mysql.com/downloads/), [SQLite](https://www.sqlite.org/download.html), [PostgreSQL](https://www.postgresql.org/download/) or [SQL Server](https://www.microsoft.com/en-in/sql-server/sql-server-downloads)
- A web server: [Nginx](http://nginx.org/en/download.html) or [Apache](https://httpd.apache.org/download.cgi)

## Installation
Please make sure your server meets all the [server requirements](https://github.com/codewaft/sevit/wiki/Installation-on-dedicated-server#Server-requirements) before starting the installation.

1. Download latest Sevit release from [Releases](https://github.com/codewaft/sevit/releases).
2. Copy the downloaded package to your server and extract it.
3. Change directory to `sevit`.
4. Copy example environment variable configuration file `.env.example` to `.env`.
5. Open `.env` file and configure following variables.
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
6. Install backend dependencies using [Composer](https://getcomposer.org/download/) by running following command.
```sh
composer install --optimize-autoloader --no-dev
```
7. Generate application key by running following command.
```sh
php artisan key:generate
```
8. Setup database by running following command.
```sh
php artisan migrate:fresh --seed
```
9. Optimize configuration, route and view loading by running following command.
```sh
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
10.  Install the frontend dependencies using [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) by running following command.
```sh
npm install
```
11. Create a production ready build of frontend by running following command.
```sh
npm run prod
```
12. Set a Cron job for every minutes to run `php artisan schedule:run` command from `sevit` directory.
```sh
* * * * * cd /path/to/sevit && php artisan schedule:run >> /dev/null 2>&1
```
13. Set proper permission to webserver to access `storage` and `bootstrap/cache` directories.
```sh
sudo chown -R $USER:www-data storage bootstrap/cache
chmod -R 775 storage  bootstrap/cache
```
14. Configure your web server as document root as `sevit/public` directory. You can find sample web server configuration files for Nginx (`nginx.conf`) and Apache (`apache.conf`) from `sevit` directory.

Once the installation completed, you can go to your domain name and sign in using admin username (`APP_USER_USERNAME`) and password (`APP_USER_PASSWORD`) you set on `.env` file.

## Video walkthrough
<a href="https://youtu.be/oY0pJJsygrI">
  <img src="https://user-images.githubusercontent.com/11629673/163992129-6bcc8fca-4903-44f7-ae94-9af39be2743f.jpeg" width="560">
</a>