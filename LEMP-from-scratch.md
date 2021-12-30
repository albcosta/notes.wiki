# SSH

Si deve registrare sul server la chiave pubblica del client che si vuole connettere.

Le chiavi registrate nel server si trovano nella directory .ssh nel file authorized_keys.

Copiare l'intera chiave pubblica nel file authorized_keys.

`ssh-rsa AAAAB3NzaC1yc2EAAAADAQ ... +WUMT40AUJLhqVw== email@gmail.com`

# Firewall

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04

`/etc# sudo ufw status` -> Status: inactive

Attenzione: se attivi il firewall non potrai più connetterti via SSH,
prima di attivarlo aggiungi OpenSSH alle applicazioni consentite

Digitando:

`sudo ufw app list`

dovresti visuallizzare:

Available applications: OpenSSH

Quindi digita:

`sudo ufw allow OpenSSH`

In alternativa si può abilitare direttamente il servizio ssh:

`sudo ufw allow ssh`

oppure abilitare la porta:

`sudo ufw allow 22`

Lanciando

`sudo ufw show added`

dovresti poter vedere la nuova regola aggiunta.

Ora si puoi abilitare il firewall:

`sudo ufw enable`

# Disable root user SSH

`useradd -m -c "Admin User" admin -s /bin/bash `

`passwd admin`

`usermod -aG sudo admin`

In ~ directory (è la home dell'utente) creare la cartella .ssh e il file authorized_keys che contiene la chiave pubblica del client.

`mkdir ~/.ssh`

`touch authorized_keys`

and paste the key.

`cd /etc/ssh/`

`nano sshd_config`

`#PermitRootLogin yes`

`AllowUsers admin`

`sudo service ssh restart`

# Preliminaries

`sudo apt install build-essential`

# Nginx

Installazione

`sudo apt install nginx`

Abilitazione Firewall

`sudo ufw allow 80`

NGINX should run as a non-root user

Create nginx user

`sudo useradd -r -s /bin/false nginx`

`passwd nginx`

Edit the user in file /etc/nginx/nginx.conf

`user nginx;`

## Disable Server Tokens

Edit nginx.conf and add this content row:

`server_tokens off;`

## Secure Nginx from Clickjacking with X-FRAME-OPTIONS

Edit nginx.conf and add this content row:

`add_header X-Frame-Options "SAMEORIGIN";`

# MariaDB

Installazione

`sudo apt install mariadb-server`

Sicurezza

`sudo mysql_secure_installation`

Per accedere alla console di MariaDB:

`sudo mariadb`

Creazione nuovo utente

`CREATE USER 'mywebsite'@'localhost' IDENTIFIED BY 'password';`
`GRANT ALL PRIVILEGES ON *.* TO 'mywebsite'@'localhost';`
`FLUSH PRIVILEGES;`

# Php

Installazione tools per aggiungere ppa

`sudo apt install software-properties-common`

Aggiunta del ppa

`sudo add-apt-repository ppa:ondrej/php`

Aggiornamento repository

`sudo apt update`

Installazione

`sudo apt install php8.1`

# Php-Fpm

Installazione

`sudo apt install php8.1-fpm`

Configure NGINX proxy requests to Php-Fpm

`server {
        listen 80;
        listen [::]:80;

        root /var/www/mywebsite/public;

        index index.php;

        server_name platform.com;

        location ~ \.php$ {
            include snippets/fastcgi-php.conf;
            fastcgi_pass unix:/var/run/php/php8.1-mywebsite-fpm.sock;
        }
}`




















# Add a website

Then create a user for the web site to serve:

`sudo useradd -r -s /bin/false mywebsite`

`passwd mywebsite`

Add user to nginx group

`usermod -a -G mywebsite nginx`

Create website root directory

`sudo mkdir /var/www/mywebsite`

Edit directory permissions, owner is website user with 770

`sudo chown -R mywebsite:mywebsite /var/www/mywebsite`

`sudo chmod 770 /var/www/mywebsite`

Create New PHP-FPM Pools

`sudo cp /etc/php/8.0/fpm/pool.d/www.conf /etc/php/8.0/fpm/pool.d/mywebsite.conf`

Delete the default pool

`sudo rm /etc/php/8.0/fpm/pool.d/www.conf`

Edit the mywebsite pool

`sudo nano /etc/php/8.0/fpm/pool.d/fpm-mywebsite.conf`

Change four lines:

Change the top line inside the brackets that sets the pool name from [www] to [mywebsite].

Change the line user = www-data to user = mywebsite.

Change the line group = www-data to group = mywebsite.

Change the line listen = /var/run/php/php7.4-fpm.sock to listen = /var/run/php/php7.4-mywebsite-fpm.sock.

Restart php-fpm service and check status

`sudo service php8.1-fpm restart`

`sudo service php8.1-fpm status`

You should see

CGroup: /system.slice/php8.0-fpm.service
         ├─70796 php-fpm: master process (/etc/php/8.1/fpm/php-fpm.conf)
         ├─70807 php-fpm: pool mywebsite
         ├─70808 php-fpm: pool mywebsite

Create the Nginx Site

`sudo nano /etc/nginx/sites-available/mywebsite`

`server {`
    `server_name mywebsite.com;`

    `access_log /var/log/nginx/mywebsite.access.log;`
    `error_log /var/log/nginx/mywebsite.error.log;`

    `root /var/www/mywebsite;`

    `index index.php;`

    `try_files $uri $uri/ /index.php?$query_string;`

    `location ~ \.php$ {`
            `fastcgi_pass unix:/var/run/php/php8.1-fpm-mywebsite.sock;`
            `include snippets/fastcgi-php.conf;`
    `}`
`}`

Create link from site availables to site enableds:

`sudo ln -s /etc/nginx/sites-available/mywebsite/etc/nginx/sites-enabled/mywebsite`

Restart nginx

`sudo service nginx restart`

Test configuration

`nano /var/www/mywebsite/index.php`

with the content

`<?php`
`phpinfo();`

Save and exit the file.

# PHP useful extensions for Laravel

`sudo apt install php8.1-bcmath php8.1-mbstring php8.1-xml php8.1-gd php8.1-zip php8.1-mysql`

# Composer

`sudo apt install php8.1-curl`

`sudo apt install php-cli`

`sudo apt install unzip`

`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`

`php -r "if (hash_file('sha384', 'composer-setup.php') === '906a84df04cea2aa72f40b5f787e49f22d4c2f19492ac310e8cba5b96ac8b64115ac402c8cd292b8a03482574915d1a8') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`

`php composer-setup.php`

`php -r "unlink('composer-setup.php');"`

Install globally

`mv composer.phar /usr/local/bin/composer`

# Node.js

`curl -fsSL https://deb.nodesource.com/setup_16.x | sudo -E bash -`

`sudo apt-get install -y nodejs`
