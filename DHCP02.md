## Setting up DHCP Server

1.  Using nmtui, change IP to `172.16.1.11/24`, default gateway is `172.16.1.2` with DNS servers being `172.16.1.12` & `172.16.1.13` Search domain is fftj.local

2. `systemctl reboot`

***

## Install DHCP service 

1.) `sudo yum install dhcp`

2.)  `sudo nano /etc/dhcp/dhcpd.conf`

3. copy over the [dhcp.conf](https://github.com/connorethanjay/FFTJ-SYS265-Final-Project/blob/main/dhcp.conf) file 

***
## Start DHCP and add to firewall 
```
systemctl restart dhcpd

sudo systemctl enable dhcpd

firewall-cmd --add-service=dhcp --permanent

firewall-cmd --reload
```