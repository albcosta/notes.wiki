# What is Vagrant ?
Vagrant is a tool that provides a simple and unified command-line interface to work with VMs managed by well-known virtualization solutions such as VirtualBox, VMWare, and Hyper-V.

![](images/img1.JPG)

# Vagrant file
A file named "Vagrantfile" is configured per project, where each project has its own isolated work environment.
The Vagrantfile is a simple text file that Vagrant reads in order to determine what needs to be done to create your working environment. The file is a description of what operating system you want to boot, physical properties of the machine you need (e.g., RAM), what software needs to be installed on the machine, and various ways you’d like to access the machine over the network. This file is meant to be placed under version control. Then, when another member of your team checks out the source of your project, they can use Vagrant to automatically and easily create their work environment without having to configure anything.
The Vagrantfile is written in a programming language named Ruby.

# Boxes
Because building a virtual machine from scratch is a resource-intensive and timeconsuming endeavor, Vagrant uses a base image and clones it to rapidly create a usable machine. In Vagrant terminology, this base image is called a box and is distributed in the form of box files. Box files is that box files are a template for a Vagrant-managed machine created later.
Boxes contain already-installed operating systems, so they’re usually quite large, ranging from a few hundred megabytes to a few gigabytes. Luckily, Vagrant will save the box file for future usage, so it won’t have to be downloaded again.
The box required is specified on a per-project basis via config.vm.box in the Vagrantfile.
Multiple Vagrant environments often share the same underlying box, so Vagrant manages boxes globally, unlike Vagrantfiles, which are managed on a per-project basis. Once a box is downloaded, it can be used by multiple projects. Because Vagrant only uses the boxes as a base image to clone from, there is never any risk of conflicting changes. File modifications in one Vagrant environment never affect another.

The box file format is nothing more than a tar file, possibly gzip compressed.

# Automated Provisioner Basics

## Shell scripts
Shell scripts, at their most basic form, are just a list of commands to run. Therefore, we can make a simple shell script with the commands that we ran earlier, but in a file.

Example

Bash Script
```
#!/usr/bin/env bash
echo "Installing Apache and setting it up..."
apt-get update >/dev/null 2>&1
apt-get install -y apache2 >/dev/null 2>&1
rm -rf /var/www
ln -fs /vagrant /var/www
```

Vagrant file
```
config.vm.provision "shell", path: "provision.sh"
```

## Chef
TODO

## Puppet
TODO

# Commands

## vagrant -v
vagrant --version

## vagrant -h
vagrant --help

## vagrant init
vagrant init precise64 http://files.vagrantup.com/precise64.box
This will involve Vagrant downloading a file that is around 300 MB, but it will save time later since we’ll continue to reuse this file.

## vagrant up
During this step, Vagrant creates a new VirtualBox machine based on the base image within the box specified in the Vagrantfile. This process involves copying large virtual hard disk files and therefore can take some time.

## vagrant ssh
Handles connecting and authenticating SSH, and drops you directly into an SSH prompt for the machine.
"exit" for ssh logout

## vagrant destroy
This command stops the running machine Vagrant is managing and destroys all resources that were created during the machine creation process. After running this command, your computer should be left at a clean state, as if you never created the guest machine in the first place.
Destroying the guest machine will shut it down and remove all traces of it by deleting hard disks, state files, and so on. After destroying the guest machine, the host machine should be returned to a pristine state as if vagrant up was never called.
Destroying a machine will cause you to lose any changes made to the machine while it was running, including any files or folders created outside of shared folders.

## vagrant suspend
This suspends the guest machine Vagrant is managing.

## vagrant halt
This command shuts down the running machine Vagrant is managing.

## vagrant status
State of the Vagrant Machine.

## vagrant reload
This command is usually required for changes made in the Vagrantfile to take effect. After making any modifications to the Vagrantfile, a reload should be called.

