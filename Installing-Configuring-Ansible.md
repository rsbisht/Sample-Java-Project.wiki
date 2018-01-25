### Installing/Configuring Ansible

1. Create a Yum repo file (Ignore if already present)
````
 # wget http://15.213.52.100:8080/repos/DevOps/projects/dragon/playbooks/roles/common/files/RHEL_7.4.repo -P /etc/yum.repos.d
````

2. Install Ansible
````
 # yum install ansible -y
````

3. Create a Project directory (example)
````
 # mkdir -p /home/projects/dragon
````

4. Download the **"dragon-playbooks.tar.gz"**
````
 # wget http://15.213.52.100:8080/repos/DevOps/projects/dragon/dragon-playbooks.tar.gz -P /home/projects/dragon
````

5. Untar the **"dragon-playbooks.tar.gz"**
````
 # tar -xzvf dragon-playbooks.tar.gz -C /home/projects/dragon
````

6. Modify the **"Vagrantfile"** for No. of CPUs, Memory, Hostname, IP address etc.

7. Modify the **"roles//vars/main.yml"** files for software location etc.

8. Update the **"inventory/hosts"** file (Example)
````
 # cat inventory/hosts

 [Dragon_Server_Hosts]
 192.168.2.20  ansible_ssh_user=root ansible_ssh_pass=vagrant

 [Dragon_Manager_Hosts]
 192.168.2.30  ansible_ssh_user=root ansible_ssh_pass=vagrant
````
