# What is Vagrant ?
Vagrant is a tool that provides a simple and unified command-line interface to work with VMs managed by well-known virtualization solutions such as VirtualBox, VMWare, and Hyper-V.

![](images/img1.JPG)

# Commands
## vagrant -v
vagrant --version
## vagrant -h
vagrant --help
## vagrant init
vagrant init precise64 http://files.vagrantup.com/precise64.box
This will involve Vagrant downloading a file that is around 300 MB, but it will save time later since we’ll continue to reuse this file.
## vagrant up

## vagrant ssh
"exit" for ssh logout

## vagrant destroy
The virtual machine will be deleted and any resources it consumed such as RAM or disk space will be reclaimed



