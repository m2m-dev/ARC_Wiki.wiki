## Admin tenant

### 1. Requirement

> PHP version 8.2.x

> Composer 2.2.x or higher

> Mysql 8.x/ MariaDB 10.x

> NodeJS v18+

> Redis (Optional)

### 2. Setup enviroment

> * Download & install [Laragon](https://laragon.org/download/index.html)

> * Upgrade to [PHP 8.2](https://windows.php.net/downloads/releases/php-8.2.17-nts-Win32-vs16-x64.zip)

> * Download php-8.2.17-nts-Win32-vs16-x64.zip

> * Extract to D:\laragon\bin\php

> * Select version PHP 8.2 on Laragon settings

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup11.png|alt=setup]]

> * Install [composer](https://getcomposer.org/download/) for local

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup12.png|alt=setup]]

> * Git clone [repository](https://github.com/arc-eco0000/dev-arpscloud-m2m-admin)

> * git checkout develop

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup25.png|alt=setup]]

> * Install vendor/ package dependence with composer

> * **composer install --ignore-platform-req=ext-zip**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup26.png|alt=setup]]

> * **npm install**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup27.png|alt=setup]]

> * **npm run prod**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup28.png|alt=setup]]

### 3. Config source + database

> * create file .env for local with command line

> * **cp .env.example .env**

> * **php artisan key:generate**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup29.png|alt=setup]]

> * Editor file .env

> * Config url domain & databases

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup30.png|alt=setup]]

> * Run migration laravel main db

> * **php artisan migrate**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup31.png|alt=setup]]

> * **php artisan db:seed**

> > [[https://github.com/m2m-dev/ARC_Wiki/blob/main/wiki%20image/setup32.png|alt=setup]]

> * Clear cache

> * **php artisan optimize:clear**

> * Restart Laragon & access [domain](http://dev-arpscloud-m2m-admin.test/) 

> > User/pass: admin/m2m12345



