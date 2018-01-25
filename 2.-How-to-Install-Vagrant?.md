### How to Install Vagrant?

1. Download the Vagrant Installation Kit
````
 # wget http://15.213.52.100:8080/repos/DevOps/Vagrant/vagrant_2.0.0_x86_64.rpm
````

2. Install Vagrant RPM
````
 #  yum localinstall vagrant_2.0.0_x86_64.rpm -y
````

3. Validate the installation
````
 # vagrant --version
````

4. Initialize Vagratnt environment
````
 # mkdir -p /home/projects/Vagrant/CentOS
 # cd /home/projects/Vagrant/CentOS
 # vagrant init centos/7
````
