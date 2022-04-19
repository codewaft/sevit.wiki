## Server requirements
Sevit has a few server requirements to install on Docker. Please make sure your server meets the following requirements before starting [installation](https://github.com/codewaft/sevit/wiki/Installation-on-Docker#Installation).

- [Docker Engine](https://docs.docker.com/engine/install/) 20.10.14 or later
- [Docker Compose](https://docs.docker.com/compose/install/) 1.29.2 or later

## Installation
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
6. Install and setup <b>Sail</b> CLI interface by running following commands.
```sh
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -v $(pwd):/var/www/html \
  -w /var/www/html \
  laravelsail/php81-composer:latest \
  composer install --ignore-platform-reqs
```
```sh
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -v $(pwd):/var/www/html \
  -w /var/www/html \
  laravelsail/php81-composer:latest \
  php artisan sail:install
```
7. Set a alias named `sail` in your shell startup file for the script `./vendor/bin/sail`.
```sh
alias sail='[ -f sail ] && bash sail || bash vendor/bin/sail'
```
8. Start containers by running following command.
```sh
sail up -d
```
9. Generate application key by running following command.
```sh
sail artisan key:generate
```
10. Setup database by running following command.
```sh
sail artisan migrate:fresh --seed
```
11. Optimize configuration, route and view loading by running following command.
```sh
sail artisan config:cache
sail artisan route:cache
sail artisan view:cache
```
12.   Install the frontend dependencies by running following command.
```sh
sail npm install
```
13.  Create a production ready build of frontend by running following command.
```sh
sail npm run prod
```
14.  Set a Cron job for every minutes to run `sail artisan schedule:run` command from `sevit` directory.
```sh
* * * * * cd /path/to/sevit && sail artisan schedule:run >> /dev/null 2>&1
```

Once the installation completed, you can go to your domain name and sign in using admin username (`APP_USER_USERNAME`) and password (`APP_USER_PASSWORD`) you set on `.env` file.

## Video walkthrough
<a href="https://youtu.be/2jqXFVonVcA">
  <img src="https://user-images.githubusercontent.com/11629673/163996082-4ffd5f87-6553-442e-a4b0-7e58286029b4.jpeg" width="560">
</a>