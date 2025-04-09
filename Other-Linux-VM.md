### Setting up Docker on Ubuntu VM

Netplan configurations:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160: 
      addresses:
        - 172.16.1.5/24
      nameservers:
        search: [fftj.local]
        addresses: [172.16.1.12, 172.16.1.13]
      routes:
        - to: default
          via: 172.16.1.2
```