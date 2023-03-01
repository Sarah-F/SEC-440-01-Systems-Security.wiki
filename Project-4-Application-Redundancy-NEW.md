# Project 4 - Application Redundancy

## Set Up u1, u2, and u3
* On u1
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes
* Open u1 and enter the following commands
```
hostnamectl set-hostname u1-sarah
sudo nano /etc/netplan/*.yaml 
```
* Make the nano file match the image below
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.201/24
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 8.8.8.8]
```
```
sudo netplan apply
```

* On u2
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes
* Open u2 and enter the following commands
```
hostnamectl set-hostname u2-sarah
sudo nano /etc/netplan/*.yaml 
```
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.202/24
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 8.8.8.8]
```
```
sudo netplan apply
```

* On u3
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes
* Open u3 and enter the following commands
```
hostnamectl set-hostname u3-sarah
sudo nano /etc/netplan/*.yaml 
```
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.203/24
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 8.8.8.8]
```
```
sudo netplan apply
```




https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/