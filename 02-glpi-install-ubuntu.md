# 02 - Install GLPI on Ubuntu

Tested with GLPI 12.0.x, Apache 2.4, MariaDB 10.11 or newer, PHP 8.3 or newer. GLPI 12 needs PHP 8.3 or later.

Replace every `<...>` placeholder. Use a strong DB password and do not commit it.

## 1. Packages

```bash
sudo apt update
sudo apt install -y apache2 mariadb-server php php-cli php-common php-mbstring \
  php-xml php-ldap php-intl php-gd php-mysql php-zip php-bcmath php-curl php-bz2 \
  php-apcu libapache2-mod-php unzip wget curl
```

On Ubuntu 24.04 you can also add `php-imap php-opcache`. On newer releases they are not in the archive, so leave them out.

## 2. Database

On MariaDB 11 the client is called `mariadb`. On older versions `mysql` also works.

```bash
sudo mariadb -e "CREATE DATABASE glpi CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
sudo mariadb -e "CREATE USER 'glpiuser'@'localhost' IDENTIFIED BY '<DB_PASSWORD>';"
sudo mariadb -e "GRANT ALL PRIVILEGES ON glpi.* TO 'glpiuser'@'localhost'; FLUSH PRIVILEGES;"
```

## 3. Download GLPI

Pick the version from the GLPI releases page on GitHub.

```bash
cd /tmp
GLPI_VER=<version, for example 12.0.3>
wget https://github.com/glpi-project/glpi/releases/download/${GLPI_VER}/glpi-${GLPI_VER}.tgz
sudo tar -xzf glpi-${GLPI_VER}.tgz -C /var/www/
sudo chown -R www-data:www-data /var/www/glpi
```

## 4. Apache

```bash
sudo bash -c 'cat > /etc/apache2/sites-available/glpi.conf <<EOT
<VirtualHost *:80>
  DocumentRoot /var/www/glpi/public
  <Directory /var/www/glpi/public>
    Require all granted
    RewriteEngine On
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^(.*)$ index.php [QSA,L]
  </Directory>
</VirtualHost>
EOT'
sudo a2enmod rewrite
sudo a2dissite 000-default
sudo a2ensite glpi
sudo apache2ctl configtest
sudo systemctl restart apache2
```

## 5. Install from the command line

```bash
sudo -u www-data php /var/www/glpi/bin/console database:install \
  --db-host=localhost --db-name=glpi --db-user=glpiuser \
  --db-password='<DB_PASSWORD>' --default-language=en_GB --no-interaction
```

Expect `Installation done.` A timezone warning can be ignored at first.

## 6. First login and hardening

1. Open `http://<server-ip>` and log in with the default admin account.
2. Change the admin password immediately.
3. Delete the unused default users.
4. Remove the install folder: `sudo rm -rf /var/www/glpi/install`
5. If other PCs cannot connect: `sudo ufw allow 80/tcp`

## 7. Backup

```bash
sudo bash -c 'mkdir -p /var/backups/glpi && chmod 700 /var/backups/glpi \
  && mariadb-dump glpi > /var/backups/glpi/glpi-$(date +%F).sql \
  && tar -czf /var/backups/glpi/glpi-files-$(date +%F).tgz -C /var/www/glpi files config'
```

Copy the backups to a second device. Keep them out of this repository.
