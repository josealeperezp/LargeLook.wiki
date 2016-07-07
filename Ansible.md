# The Ansible folder structure

Inside the ansible folder, you will find the following: 

* host_vars: contains variables that are used for the playbooks

* roles: contains the playbooks

* *.yml: represent the playbooks that are defined inside roles. Another way to see it: represents the modules that will be installed. For example, one of the modules is API, then there is a .yml file called api and a playbook inside the roles folder

* loca, remot, etc: represents the environment in where the playbooks can be installed.

# Inside host vars

You will find several files which name is an IP. Its name means the host in where the variables defined in the files applies. For example, the IP for API is 52.39.224.145 then the file name is this IP, all variable inside the file 52.39.224.145 will be available in the playbooks that you install in the host 52.39.224.145.

# Inside roles

There are several folder. Each folder represents a playbook. A playbook is a module or a program or an application that we want to install in some virtual machine. Each of this folder has a structure similar, with a few differences. For more details about the complete structure, refer to this [link](http://docs.ansible.com/). 

For example, lets take a look at the API folder. This folder contains the following folders:

* meta: the main.yml inside has the name of the dependencies (other roles that need to be installed before the installation of the current playbook)

* tasks: the main.yml inside has the instructions (like bash commands) that need to be executed for the playbook to be installed. This file actually represents the installation scripts of our module. 

* templates: contains the configuration files that will be send to the virtual machine in where we are installing our module. Normally this folder contains the .ini, .properties, .conf, etc...

* files: most of the case this file is a symbolic link to a real folder in where are the files that we want to seen to the virtual machine. In some case those files represents the application that we want to install. 