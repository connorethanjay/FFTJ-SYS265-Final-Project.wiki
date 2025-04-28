### Setting up MGMT02 on Ubuntu 

Netplan configurations:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160: 
      addresses:
        - 172.16.1.25/24
      nameservers:
        search: [fftj.local]
        addresses: [172.16.1.12, 172.16.1.13]
      routes:
        - to: default
          via: 172.16.1.2
```
Ansible playbook
```
- name: Linux Connectivity Check
  hosts: linux
  become: true
  tasks:
    - name: Ping Linux nodes
      ansible.builtin.ping:

- name: Windows Connectivity Check
  hosts: windows
  gather_facts: false
  tasks:
    - name: Ping Windows nodes
      ansible.windows.win_ping:
```

Ansible add domain user file Domain Yml

```
- name: Add a new domain user on Windows
  hosts: _windows
  gather_facts: yes
  tasks:
    - name: Add a new domain user
      win_user:
        name: "fftjsbro"
        password: "Maker90!"
        state: present
        domain: "fftj.local"
```

add_domain_user.yml 

```
- name: Windows Domain User
  hosts: windows
  gather_facts: no
  tasks: 
    - name: Create User HEROBOB
      win_shell: new-ADUser -Name "HEROBOB" - AccountPassword (ConvertTo-SecureString "StrongP@$$w0rd123!" -AsPlainText) -Enabled $true

```

dockerplay.yml

```
- name: Install Docker on Rocky Linux 8.6 
  hosts: linux
  become: true
  tasks:
    -name: Install required dependencies 
     dnf:
       name:
         - yum-utils
       state: present

    - name: Add Docker repository
      command: dnf config-manager -add-repo https://download.docker.com/linux/centos/docker-ce.repo
      args:
        creates: /etc/yum.repos.d/docker-ce.repo

    - name: Install Docker packages
      dnf:
        name: 
          - docker-ce
          - docker-ce-cli
          - containerd.io
        state: present

-name: Start and enable Docker service
 systems: 
   name: docker
   state: started
   enabled: yes

``` 

inventory2.txt

```

[linux]
util-fftj

[window]
dc01-fftj ansible_host=172.16.1.12 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dco2-fftj ansible_hosts=172.16.1.13 ansible_user_deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dfs01-fftj ansible_host=172.16.1.16 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
DFS02-fftj ansible_host=172.16.1.17 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false

```











