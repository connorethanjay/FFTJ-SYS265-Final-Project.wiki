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