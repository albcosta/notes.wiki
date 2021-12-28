# SSH
Si deve registrare sul server la chiave pubblica del client che si vuole connettere.

Le chiavi registrate nel server si trovano nella directory .ssh nel file authorized_keys.

Copiare l'intera chiave pubblica nel file authorized_keys.

ssh-rsa AAAAB3NzaC1yc2EAAAADAQ ... +WUMT40AUJLhqVw== email@gmail.com

# Firewall

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04

/etc# sudo ufw status -> Status: inactive

Attenzione: se attivi il firewall non potrai più connetterti via SSH,
prima di attivarlo aggiungi OpenSSH alle applicazioni consentite

Digitando:

sudo ufw app list

dovresti visuallizzare:

Available applications: OpenSSH

Quindi digita:

sudo ufw allow OpenSSH

In alternativa si può abilitare direttamente il servizio ssh:

sudo ufw allow ssh

oppure abilitare la porta:

sudo ufw allow 22

Lanciando

sudo ufw show added

dovresti poter vedere la nuova regola aggiunta.

Ora si puoi abilitare il firewall:

sudo ufw enable

# Nginx

sudo apt update

sudo apt install nginx

sudo service nginx start

sudo service nginx stop

sudo service nginx status

sudo ufw allow 80

# MariaDB

sudo apt update

sudo apt install mariadb-server

sudo mysql_secure_installation

Per verificare se il servizio è attivo:

sudo systemctl status mariadb

Per accedere alla console di MariaDB:

sudo mariadb

Per visualizzare i db:

show databases;

# Php

sudo apt install software-properties-common

sudo add-apt-repository ppa:ondrej/php

sudo apt update

sudo apt install php8.0

# Php-Fpm

sudo apt install php8.0-fpm

Configure NGINX proxy requests to Php-Fpm

`server {

    # . . . other code

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.0-fpm.sock;
    }

}`

# Secure Ubuntu

## Disabling unused services

apt install net-tools

And stop eventually service not necessary.

## NGINX should run as a non-root user

sudo useradd -r -s /bin/false nginx

Edit the user in file /etc/nginx/nginx.conf

user nginx;

The create a user for the web site to serve:

useradd mywebsite

passwd mywebsite

usermod -a -G mywebsite nginx

sudo mkdir /var/www/mywebsite

sudo chown -R mywebsite:mywebsite /var/www/mywebsite

sudo chmod 770 /var/www/mywebsite

Create New PHP-FPM Pools

sudo cp /etc/php/8.0/fpm/pool.d/www.conf /etc/php/8.0/fpm/pool.d/mywebsite.conf

Delete the default pool

sudo rm /etc/php/8.0/fpm/pool.d/www.conf

sudo nano /etc/php/8.0/fpm/pool.d/fpm-mywebsite.conf




## Disable Server Tokens
