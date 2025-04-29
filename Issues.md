## Issues 

# Ansible hosts

We had some issues getting some of the hosts setup with ansible. One of the ports that ansible needs (port 5985) was not getting allowed through or was not being specified by the windows hosts. The solution that I found was to add the ansible_port in the hosts file along with specifying ansible to use winrm. Below is an example of what one a windows host would look like for us when setting it up. 
```
[windows]
**Whatevercomputer-fftj** ansible_host=**ComputerIP** ansible_user=deployer ansible_password=Maker90! ansible_connection=winrm ansible_port=5985 ansible_winrm_transport=basic ansible_winrm_server_cert_validation=ignore ansible_become=false
```
It's also important to note that the deployer account needs to be setup on all systems and needs to have elevated root or admin privileges or ansible will not be able to work.


# DHCP
We ran into an issue with DHCP not working on Wks01 and Wks02. We found that DHCP was not fully set up correctly using Ipv6 addresses and had to make sure that we installed the Ipv4 dhcp service. After that the workstations were still not working and we had to manually add static ip's to them in order for them to be able to reach the DHCP server. After that we set them back to setting the ip automatically with dhcp, then did `ipconfig /release` to get rid of the old DHCP address and `ipconfig /renew` to get the new ip from the DHCP server. This seemed to fix it and we were able to continue on with the project. 


