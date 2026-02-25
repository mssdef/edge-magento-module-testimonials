# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This repository contains `Edge_Testimonials`, a **Magento 1.x module** that adds testimonials management (CRUD via admin, JSON API endpoint for frontend). It is **not** a standalone application — it must be installed into a Magento 1.x (or OpenMage LTS) host instance to run.

### Development Environment

- **PHP 7.4** is required (installed via `ppa:ondrej/php`). Set the default with `sudo update-alternatives --install /usr/bin/php php /usr/bin/php7.4 74`.
- **Composer 2.x** must be installed directly from getcomposer.org (the Ubuntu-packaged version requires PHP 8.x syntax).
- **MySQL 8.0** is the database backend. The socket directory `/var/run/mysqld/` needs `chmod 755` after starting MySQL (`sudo chmod 755 /var/run/mysqld`).
- **OpenMage LTS** (v20.13.0 for PHP 7.4 compat) is installed at `/opt/magento` as the host Magento application.
- **Apache 2** serves the application on port **8080** with `mod_php7.4` and `mod_rewrite` enabled.

### Running the Module

The module files are installed into the Magento instance at:
- `app/code/local/Edge/Testimonials/` → `/opt/magento/app/code/local/Edge/Testimonials/`
- `app/etc/modules/Edge_Testimonials.xml` → `/opt/magento/app/etc/modules/Edge_Testimonials.xml`

After modifying module source files in `/workspace`, copy them to `/opt/magento`:
```
cp -r /workspace/app/code/local/Edge /opt/magento/app/code/local/
cp /workspace/app/etc/modules/Edge_Testimonials.xml /opt/magento/app/etc/modules/
```

### Starting Services

```bash
# Start MySQL
sudo mysqld --user=mysql --daemonize
sudo chmod 755 /var/run/mysqld

# Start Apache
sudo apachectl start
```

The application is then accessible at `http://localhost:8080/`.

### Admin Credentials

- URL: `http://localhost:8080/admin/`
- Username: `admin`
- Password: `Admin12345678!!`

### Lint / Test / Build

- **PHP Lint:** `find app -name "*.php" -exec php7.4 -l {} \;` (run from `/workspace`)
- **Composer Install:** `composer install --no-interaction` (run from `/workspace`; must first allow the plugin with `composer config --no-plugins allow-plugins.magento-hackathon/magento-composer-installer true`)
- **No automated tests** are included in this module.
- **No build step** is required — module is pure PHP/XML.

### Key Endpoints

- **Admin panel:** CMS > Testimonials (CRUD for testimonials)
- **Frontend page:** `http://localhost:8080/testimonials/`
- **AJAX JSON API:** `http://localhost:8080/testimonials/index/ajaxProducts/?page=1` (returns paginated testimonials as JSON)

### Gotchas

- The Ubuntu-packaged `composer` (from `apt`) uses PHP 8.x union type syntax and crashes under PHP 7.4. Always use the self-installed Composer at `/usr/local/bin/composer`.
- OpenMage LTS v20.16+ requires PHP 8.1+; use v20.13.x for PHP 7.4 compatibility.
- The module's frontend `indexAction` renders a layout but has no template bundled — it renders an empty content area. The AJAX endpoint at `/testimonials/index/ajaxProducts/` correctly returns JSON data.
- MySQL's socket directory `/var/run/mysqld/` defaults to `drwx------` permissions after daemon start, which blocks non-root users. Run `sudo chmod 755 /var/run/mysqld` after starting MySQL.
