Sevit is following modern frontend development workflow using Node.js. So in order to create a production build after the configuration, we need Node.js installed on the installing machine. But unfortunately [cPanel doesn't have official Node.js support] yet. And so most of the cPanel based shared hosting providers doesn't offer Node.js support instead they suggest to use VPS.

Because of these reason we'll have to create a production build from local machine and then copy it to cPanel server to complete the installation. So the installation process split into two parts, one **Configuration**, from local machine) and then **Installation**, from cPanel server.

Sevit is following a modern frontend development workflow using Node.js. That means to create a production build after the configuration, we need Node.js installed on the deploying machine.

But unfortunately, [cPanel doesn't have official Node.js support]((https://docs.cpanel.net/knowledge-base/web-services/how-to-install-a-node.js-application/)) yet. And so, most of the cPanel based shared hosting providers don't offer Node.js support. Instead, they suggest using VPS.

Because of this reason, we are providing generic installation documentation that works whether Node.js supported shared hosting or not.

So the installation process is split into two parts, one [Configuration](https://github.com/codewaft/sevit/wiki/Installation-on-cPanel#Configuration-from-local-machine), from the local machine, and then [Installation](https://github.com/codewaft/sevit/wiki/Installation-on-cPanel#Installation-on-cPanel), from the cPanel server.

## 1. Configuration from local machine
### System requirements
Sevit has a few system requirements to configure the package from local machine. Please make sure your local machine meets the following requirements before starting [configuration](https://github.com/codewaft/sevit/wiki/Installation-on-cPanel#Configuration).
- [Node.js](https://nodejs.org/en/download/) 16.14.2 or later
### Configuration
1. Download latest Sevit release from [Releases](https://github.com/codewaft/sevit/releases).
2. Extract the package and change directory to `sevit`.
3. Copy example environment variable configuration file `.env.example` to `.env`.
4. Open `.env` file and configure following variables.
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
5.  Install the frontend dependencies using [NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) by running following command.
```sh
npm install
```
6. Create a production ready build of frontend by running following command.
```sh
npm run prod
```
You can compress the `sevit` directory once the configuration completed and continue the [Installation on cPanel](https://github.com/codewaft/sevit/wiki/Installation-on-cPanel#Installation-on-cPanel).

## 2. Installation on cPanel
### Server requirements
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
### Installation
1. Upload the compressed package to `public_html/sevit` using **File Manager** and extract it.
2. Open **Terminal** and change directory to `public_html/sevit`.
3. Install backend dependencies using [Composer](https://getcomposer.org/download/) by running following command.
```sh
composer install --optimize-autoloader --no-dev
```
4. Generate application key by running following command.
```sh
php artisan key:generate
```
5. Setup database by running following command.
```sh
php artisan migrate:fresh --seed
```
6. Optimize configuration, route and view loading by running following command.
```sh
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
7.   Set a Cron job for every minutes to run `php artisan schedule:run` command from `public_html/sevit` directory.
```sh
* * * * * cd /path/to/public_html/sevit && php artisan schedule:run >> /dev/null 2>&1
```
8.  Set document root to `sevit/public/index.php` using `.htaccess`.
```apacheconf
<IfModule mod_rewrite.c>
  DirectoryIndex sevit/public/index.php
</IfModule>
```

Once the installation completed, you can go to your domain name and sign in using admin username (`APP_USER_USERNAME`) and password (`APP_USER_PASSWORD`) you set on `.env` file.
