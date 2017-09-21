# Install Vagrant
# Installing the Homestead Vagrant Box
```
vagrant box add laravel/homestead
```
# Create VM folder
```
cd C:/
mkdir VM
```
# Download Homestead
```
cd C:\VM
git clone https://github.com/laravel/homestead.git Homestead
```
# Create Homestead.yaml configuration file
```
init.bat
```
# Generate SSH keys
Generate keys and set the key files in Homestead.yaml
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"