



# Laravel Octane + Swoole Docker Image

A production-ready Docker image for running **Laravel Octane** with the **Swoole** server on **PHP 8.3 CLI**.

## Features

* PHP 8.3 CLI
* Composer 2
* Laravel Octane
* Swoole Server
* PDO MySQL
* PCNTL
* POSIX
* Sockets
* Optimized Composer installation
* Production-ready autoloader

---

## Included Packages

System packages:

* git
* curl
* unzip
* gcc
* make
* autoconf
* pkg-config
* libssl-dev
* libzip-dev
* libcurl4-openssl-dev
* libbrotli-dev
* libzstd-dev

PHP Extensions:

* pdo
* pdo_mysql
* sockets
* pcntl
* posix
* swoole (via PECL)

---

## Build

```bash
docker build -f DockerFile .
```

---

## Run

```bash
docker run -p 8000:8000 laravel-octane
```

The application will be available at:

```
http://localhost:8000
```

---

## Default Command

The container starts Laravel Octane using Swoole:

```bash
php artisan octane:start \
    --server=swoole \
    --host=0.0.0.0 \
    --port=8000
```

---

## Environment

The image sets:

```text
COMPOSER_CURL_OPTS=--http1.1
```

to improve Composer compatibility in some network environments.

---

## Notes

* `composer install` is executed with production flags:

    * `--no-dev`
    * `--prefer-dist`
    * `--optimize-autoloader`
    * `--no-interaction`

* If `laravel/octane` is not already installed, the Docker build attempts to install it automatically.

* Swoole is installed using PECL and enabled during the image build.

---

## Exposed Port

```
8000
```

---

## Recommended Usage

For production deployments, mount only the required environment files and persistent storage:

```bash
docker run \
    -p 8000:8000 \
    --env-file .env \
    laravel-octane
```

---

## Requirements

* Docker
* Laravel 10+ / Laravel 11+
* PHP 8.3 compatible project
* MySQL (or another supported database)

---














# Docker Laravel Octane + Swoole


این Dockerfile یک محیط آماده برای اجرای پروژه‌های **Laravel** با استفاده از **Laravel Octane** و **Swoole** بر پایه **PHP 8.3 CLI** فراهم می‌کند.

---

# امکانات

* PHP 8.3 CLI
* Composer 2
* Laravel Octane
* Swoole
* پشتیبانی از MySQL (PDO)
* افزونه‌های Sockets، PCNTL و POSIX
* نصب بهینه وابستگی‌های Composer
* مناسب برای محیط Production

---

# پیش‌نیازها

* Docker
* پروژه Laravel (نسخه 10 یا 11)
* فایل‌های `composer.json` و `composer.lock`

---

# ساخت Image

```bash
docker build -f DockerFile .
```

---

# اجرای Container

```bash
docker run -p 8000:8000 laravel-octane
```

پس از اجرا، برنامه از طریق آدرس زیر در دسترس خواهد بود:

```
http://localhost:8000
```

---

# افزونه‌های نصب‌شده

### وابستگی‌های سیستمی

* git
* curl
* unzip
* gcc
* make
* autoconf
* pkg-config
* libssl-dev
* libzip-dev
* libcurl4-openssl-dev
* libbrotli-dev
* libzstd-dev

### افزونه‌های PHP

* pdo
* pdo_mysql
* sockets
* pcntl
* posix
* swoole (از طریق PECL)

---

# نحوه اجرا

کانتینر به‌صورت پیش‌فرض Laravel Octane را با Swoole اجرا می‌کند:

```bash
php artisan octane:start \
    --server=swoole \
    --host=0.0.0.0 \
    --port=8000
```

---

# تنظیمات Composer

برای جلوگیری از برخی مشکلات شبکه هنگام نصب پکیج‌ها، متغیر زیر تنظیم شده است:

```text
COMPOSER_CURL_OPTS=--http1.1
```

---

# نکات

* وابستگی‌های Composer با تنظیمات مناسب Production نصب می‌شوند:

    * `--no-dev`
    * `--prefer-dist`
    * `--optimize-autoloader`
    * `--no-interaction`

* در صورتی که پکیج **Laravel Octane** در پروژه وجود نداشته باشد، Docker هنگام Build تلاش می‌کند آن را نصب کند.

* افزونه **Swoole** از طریق PECL نصب و فعال می‌شود.

* پورت پیش‌فرض سرویس **8000** است.

---

# اجرای پروژه با فایل `.env`

پیشنهاد می‌شود برای اجرای پروژه، فایل تنظیمات محیطی را نیز به کانتینر معرفی کنید:

```bash
docker run \
    -p 8000:8000 \
    --env-file .env \
    laravel-octane
```

---

# ساختار کلی

این Docker Image مراحل زیر را انجام می‌دهد:

1. نصب وابستگی‌های سیستم
2. نصب Composer
3. نصب افزونه‌های PHP
4. نصب وابستگی‌های پروژه با Composer
5. نصب Laravel Octane (در صورت نیاز)
6. نصب و فعال‌سازی Swoole
7. اجرای Laravel Octane روی پورت 8000

---

