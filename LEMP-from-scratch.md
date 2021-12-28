# SSH
Si deve registrare sul server la chiave pubblica del client che si vuole connettere.

Le chiavi registrate nel server si trovano nella directory .ssh nel file authorized_keys.

Copiare l'intera chiave pubblica nel file authorized_keys.

ssh-rsa AAAAB3NzaC1yc2EAAAADAQ ... +WUMT40AUJLhqVw== email@gmail.com

# Nginx

sudo apt update
sudo apt install nginx

sudo service nginx start