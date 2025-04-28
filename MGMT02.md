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

playbook2.yml

```

---
- name: installing yum package
  hosts: linux
  become: yes
  tasks: 
    - name: installing tmux
      ansible.builtin.yml:
        name: tmux
        state: present

```

windomainuser.yml

```

- name: Add a new domain user on Windows Domain
  hosts: windows
  gather_facts: yes
  tasks:
    - name: Add a new domain user to the domain
      community.windows.win_domain_user:
        name: "fftjsbro"
        password: "Makeer90!" 
        state: present
        domain_username: "deployer@fftj.local"
        domain_password: "Maker90!"
        path: "CN=Users,DC=fftj,DC=local"

```

add_user.yml

```

- name: Add a local linux user 
  hosts: localhost
  become: true 

  task: 
    - name: Create a new user
      user:
        name: finaluser
        comment: "New User Account"
        shell: /bin/bash
        create_home: yes
        password: '$6$rgbeNgawwP.wr/Xe$8/g4Ssw0RIz3FUruutsN9I1QIx2HYacheZIY5Pfob7p0OeOWDEq8xs97gDXI/Y5RgV0o4bPanj7RowP.NTQUH.'

```

hosts.ini

```

[windows]
wks02-fftj ansible_host=172.16.1.101 ansible_user=deployer ansible_password=Masker90! ansible_connection=winrm ansible_port5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false

```

inventory.txt

```

[linux]
util-fftj
dhcp01-fftj
dhcp02-fftj
docker01-fftj

[window]
dc01-fftj ansible_host=172.16.1.12 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dc02-fftj ansible_hosts=172.16.1.13 ansible_user_deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dfs01-fftj ansible_host=172.16.1.16 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
DFS02-fftj ansible_host=172.16.1.17 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false

```

winhosts.txt

```

[window]
dc01-fftj ansible_host=172.16.1.12 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false

[windows.vars]
ansible_shell_type=powershell

```

dockerinv.txt

```

[linux]
util-fftj

```

inventory1.txt

```

[linux]
docker01-fftj

[windows]
dc01-fftj ansible_host=172.16.1.12 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dc02-fftj ansible_hosts=172.16.1.13 ansible_user_deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
dfs01-fftj ansible_host=172.16.1.16 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
DFS02-fftj ansible_host=172.16.1.17 ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false

```

playbook1.yml nmap script install

```

---
- name: Install nmap on Linux hosts
  hosts: linux
  become: yes
  tasks:
    - name: install nmap
      ansible.builtin.apt
        name: nmap
        state: present

```

test-play.yml

```

- name: Linux Connectivity Check
  hosts: Linux
  become: true
  tasks:
    - name: Ping Linux nodes
      ansible.builtin.ping:

- name: Windows Connectivity Check
  hosts: windows
  gather_facts: true
  tasks:
    -name: Ping Windows nodes
     ansible.windows.win_ping:

```



