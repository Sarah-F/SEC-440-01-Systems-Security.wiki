# Web and Proxy Redundancy

## Game Plan

* Set up web02, create http pages for web01 and web02 that shows their hostnames
* eth2: add eth2 to vyos 1 and 2, add vrrp to vyos 1 and 2, put vyos 1 and 2 on OTP
* set up ha proxies, 
* Change ip of port forwarding to ha proxy
* Set up keepalived on ha proxies
* Set up vrrp on ha proxies

| Machines | IP |
| - | - |
| xubuntu-wan (wan)/24 | 10.0.17.55 |
| xubuntu-lan (wan)/24 | 10.0.5.6 |
| vyos1-eth0 (wan)/24 | 10.0.17.25 |
| vyos1-eth1 (lan)/24 | 10.0.5.2 |
| vyos2-eth0 (wan)/24 | 10.0.17.85 |
| vyos2-eth1 (lan)/24 | 10.0.5.3 |
| vrrp (wan)/24 | 10.0.17.115 |
| vrrp (lan)/24 | 10.0.5.1 |
| web01 (lan)/24 | 10.0.5.100 |
| web02 (lan)/24 | 10.0.5.101 |

| Network Ranges | IP |
| - | - |
| OPT | 10.0.6.0/24 |
| LAN | 10.0.5.0/24 |
| DMZ | 10.0.4.0/24 |
| WAN | 10.0.17.0/24 |

wan default gateway: 10.0.17.2

## Setting up web02
* On the vcenter homepage, click edit settings, change network adapter 1 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/215809387-160e4fe3-cbe2-47e9-afea-8e84d09d2bdf.png)

* log into web01
* type ```nmtui```
* select edit a connection
  * Change IPv4 from automatic to manual
  * IP addr: 10.0.5.101/24
  * Gateway and DNS servers: 10.0.5.1
![image](https://user-images.githubusercontent.com/60114072/215812519-8fc826c2-ff74-4372-aa5c-9486e10b5d32.png)

* Go back to main menu of nmtui and select set system hostname, change hostname to web02-sarah
![image](https://user-images.githubusercontent.com/60114072/215812890-8acf3c0c-7ee1-46a8-b4a2-c0703387a624.png)

* Go back to web02 and ```ping 8.8.8.8```. to test connection to internet
![image](https://user-images.githubusercontent.com/60114072/215813875-da467b89-e32d-4e03-b5ae-f136ecc6c947.png)

## Install Apache on web02
* Open web02
```
sudo yum update
yum install httpd
systemctl start httpd
systemctl enable httpd.service
firewall-cmd --add-service=http --permanent
firewall-cmd --reload
```

## Creating web01 and web02 webpages with hostnames
* Log into web01
```
cd /var/www/html
nano index.html
web01-sarah
```
![image](https://user-images.githubusercontent.com/60114072/215825582-fdca6c60-4b59-4df0-b0e0-8d0fd7e270eb.png)

* Log into web02
```
cd /var/www/html
nano index.html
web02-sarah
```
![image](https://user-images.githubusercontent.com/60114072/215826023-9d470c9b-285e-4066-b88d-5bf69f20dc21.png)

## Put vyos1 and vyos2 on the OPT network
* On the vcenter homepage, right click vyos1, click edit settings, click add new device, add a new network adapter, put it on SEC440-01-OPT-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/215827930-7f4a8c24-fdf5-41b0-b2de-258fbd630df1.png)

* On the vcenter homepage, right click vyos2, click edit settings, click add new device, add a new network adapter, put it on SEC440-01-OPT-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/215828231-0aaf7e98-41b0-4fd0-aa5a-51501e7d9d5e.png)

## Put ha1 and ha2 on the OPT network
* On the vcenter homepage, right click vyos1, click edit settings, change/put Network Adapter 1 on SEC440-01-OPT-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/215834593-2c56855c-7b97-4772-91d3-fc12eb32f5e8.png)

* On the vcenter homepage, right click vyos2, click edit settings, change/put Network Adapter 1 on SEC440-01-OPT-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/215834707-69eb30d9-11fa-4343-8d0c-0417978a1da1.png)

## Vyos settings
* On vyos1
```
show interfaces
configure
set interfaces ethernet eth2 description "To OPT"
set interfaces ethernet eth2 address 10.0.6.2/24
commit
save
show interfaces
# Nat rules
configure
set nat source rule 20 description "NAT FROM OPT to WAN"
set nat source rule 20 outbound-interface eth2
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/215839639-2f6e6a84-8228-4be9-af21-02ac69e4a357.png)

* on vyos2
```
show interfaces
configure
set interfaces ethernet eth2 description "To OPT"
set interfaces ethernet eth2 address 10.0.6.3/24
commit
save
show interfaces
# Nat rules
configure
set nat source rule 20 description "NAT FROM OPT to WAN"
set nat source rule 20 outbound-interface eth2
set nat source rule 20 source address 10.0.6.0/24
set nat source rule 20 translation address masquerade
commit
save
show nat source rule 20
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.6.1
set service dns forwarding allow-from 10.0.6.0/24
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/215839429-127034fa-ca5e-4055-b16d-e21301205bc3.png)


## Configure VRRP
*  Configure VRRP group on vyos1
```
configure
set high-availability vrrp group OPT vrid 30
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '200'
set high-availability vrrp group OPT address 10.0.6.1/24

set high-availability vrrp group OPT vrid 40
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '200'
set high-availability vrrp group OPT address 10.0.6.10/24

show high-availability vrrp
commit
save
exit
show vrrp
```
![image](https://user-images.githubusercontent.com/60114072/215840122-c6c28878-a396-475d-915f-4f0f66161c96.png)

* Configure VRRP group on vyos2
```
configure
set high-availability vrrp group OPT vrid 30
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '100'
set high-availability vrrp group OPT address 10.0.6.1/24


set high-availability vrrp group OPT vrid 40
set high-availability vrrp group OPT interface eth2
set high-availability vrrp group OPT priority '100'
set high-availability vrrp group OPT address 10.0.6.10/24

show high-availability vrrp
commit
save
exit
show vrrp
```
![image](https://user-images.githubusercontent.com/60114072/215840349-12b0e1c5-e2b4-4ce5-8014-f0550e1ba389.png)

## Set up keepalived between ha1 and ha2
* https://docs.vmware.com/en/vRealize-Operations/8.10/vrops-manager-load-balancing/GUID-EC001888-776B-42D5-9843-719EF08AB940.html 
* https://tizutech.com/ubuntu-netplan-gateway4-has-been-deprecated/
### Set up ha1 and ha2
* Open ha1, set hostname and IP address
```
hostnamectl set-hostname ha1-sarah
sudo nano /etc/netplan/*.yaml 
```
* Make the nano file match the image below
<img width="441" alt="Screen Shot 2023-02-05 at 12 12 03 PM" src="https://user-images.githubusercontent.com/60114072/216833811-db7f05dd-07f4-4993-9ec8-24ae160494d1.png">
```
sudo netplan apply
```

* Open ha2, set hostname and IP address
```
hostnamectl set-hostname ha2-sarah
sudo nano /etc/netplan/*.yaml 
```
* Make the nano file match the image below
<img width="422" alt="Screen Shot 2023-02-05 at 12 08 05 PM" src="https://user-images.githubusercontent.com/60114072/216833617-36116cd9-04b3-40c6-9add-6d9bcf636682.png">
```
sudo netplan apply
```


-Add 10.0.6.10 to vrrp
-After you set up ha proxies, change ips of port forwarding to those of the ha proxies.