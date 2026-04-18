### Installation process

You will need a LAMP stack. In this process, we use Apache, MariaDB and PHP 8.3
- Install PHP and extensions required by Laravel : `apt install php8.3 php8.3-ctype php8.3-bcmath php8.3-curl php8.3-common php8.3-mbstring php8.3-xml php8.3-imagick`
- Create and set up BDD :
    - `mysql -u root -p`
    - `CREATE DATABASE yourDBName;`
    - `CREATE USER 'yourDBUser'@'localhost' IDENTIFIED BY 'YourPassword';`
    - `GRANT ALL PRIVILEGES ON yourDBName.* TO 'yourDBUser'@'localhost';`
> [!WARNING]
> You will need to store the credential in the .env file !
- Install the tools we will use to get PDF data
    - `apt install mupdf-tools poppler-utils` 
- Install Imagick and Ghostscript
    - `apt install ghostscript`
- In order to allow ImageMagick to process PDF files, you edit the following file: `/etc/ImageMagick-6/policy.xml`
    - Locate `<policy domain="coder" rights="none" pattern="PDF" />`
    - and comment it : `<!--<policy domain="coder" rights="none" pattern="PDF" />-->`
- Clone the app and move it to where you want
- run `composer install`
- run `npm install` and `npm run build`
- edit .env file
- `php artisan key:generate`
- `php artisan migrate`
- `php artisan db:seed`
> [!NOTE]
> There is no need to run php `artisan storage:link`

Install Latex (WIP)
sudo apt install texlive-fonts-recommended texlive-fonts-extra -y
poppler-utils

If Mary didn't install correctly, rerun : `php artisan mary:install` then `npm run build`.

An admin user is created, so you can log in with : Mail : `admin@system.localhost` / Password : `d4d5ehdpdepd81 `

> [!CAUTION]
> Don't forget to change the password after the first login, or better, create a new admin account and remove the default !

Create the Cron Task (for generating the thumbnails, sending notifications)
- `crontab -e -u www-data`
- add `*/5  *  *  *  * php /path/artisan queue:work --stop-when-empty`

- Create the Apache2 site file :
```
<VirtualHost *:80>
    DocumentRoot /path/to/public_folder
    ServerName blog.paulhenry.eu
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
    <Directory /path/to/public_folder>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```

- Optionally, you can use Firebase to send push notifications to the users
- You can add https with certbot.
### Make the app a PWA
Optionally, you can make the app a PWA. To do this, add `PWA=true` to the `.env` file. You can edit the manifest through `manifest.webmanifest` in the `public` folder.
> [!WARNING]
> Only registered users can use this function.
### Add Push Notifications
Optionally, you can add push notifications function to the app in order to inform users of the publishing of a post. This function use Firebase Cloud Messaging to work. To enable it, simply add `FirebasePush=true` to the `.env` file. You need to configure FCM and RSCMS

All is OK, you can go to the website and, as an admin user, create a curriculum, then schools, then levels and courses of the curriculum. Then, you can create your first post !