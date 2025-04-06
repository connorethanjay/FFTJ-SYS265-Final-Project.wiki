### Setting up Docker on Ubuntu VM

Netplan configurations:
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160: 
      addresses:
        - 172.16.1.5/24  # Your desired static IP
      nameservers:
        search: [fftj.local]
        addresses: [172.16.1.12, 172.16.1.13]
      routes:
        - to: default
          via: 172.16.1.2
```
Set the hostname  

`` sudo hostnamectl set-hostname docker01-fftj``

***
# Docker Install 

Sometimes I have some issues install Docker specifically on Ubuntu. I resort to this method when the traditional install does not work.

```
# Download the key file
curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o docker.gpg

# Manually inspect the key to verify it downloaded correctly
cat docker.gpg

# Import it to apt's trusted keyring directory
sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-archive-keyring.gpg docker.gpg

# Clean up the temporary file
rm docker.gpg
```

Setting up the repository using a slightly different approach:
```
# Determine Ubuntu version codename
UBUNTU_CODENAME=$(lsb_release -cs)

# Add the repository without GPG verification in the sources.list entry
echo "deb [arch=$(dpkg --print-architecture)] https://download.docker.com/linux/ubuntu $UBUNTU_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
Update and install docker
```
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
Verify
```
sudo systemctl status docker
docker --version
```

***

# Heimdall install 