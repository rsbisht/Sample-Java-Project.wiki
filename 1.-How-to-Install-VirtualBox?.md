### How to Install VirtualBox?

1. Download the VirtualBoxInstallation Kit
````
 # wget http://15.213.52.100:8080/repos/DevOps/VirtualBox/VirtualBox-5.1-5.1.26_117224_el7-1.x86_64.rpm
````

2. Install VirtualBox RPM
````
 #  yum localinstall VirtualBox-5.1-5.1.26_117224_el7-1.x86_64.rpm -y
````

3. Run VirtualBox Configuration
````
 # /sbin/vboxconfig
````

4. Validate the installation
````
 # vboxmanage --version
````

5. Set the Path of Virtual Machines
````
 # mkdir -p /home/VirtualMachines
 # vboxmanage setproperty machinefolder /home/VirtualMachines
````
