# What is Vagrant ?
Vagrant is a tool that provides a simple and unified command-line interface to work with VMs managed by well-known virtualization solutions such as VirtualBox, VMWare, and Hyper-V.

![](images/img1.JPG)

# Vagrant file
A file named "Vagrantfile" is configured per project, where each project has its own isolated work environment.
The Vagrantfile is a simple text file that Vagrant reads in order to determine what needs to be done to create your working environment. The file is a description of what operating system you want to boot, physical properties of the machine you need (e.g., RAM), what software needs to be installed on the machine, and various ways you’d like to access the machine over the network. This file is meant to be placed under version control. Then, when another member of your team checks out the source of your project, they can use Vagrant to automatically and easily create their work environment without having to configure anything.
The Vagrantfile is written in a programming language named Ruby.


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



