# Web and Proxy Redundancy

## Game Plan

* Set up web02
  * Install Apache on web02
  * Create http pages for web01 and web02 that shows their hostnames
* Put vyos1 and vyos2 on the OPT network, add OPT setting to vyos
* Put ha1 and ha2 on the OPT network
* Configure VRRP for OPT
* ha1 and ha2
  * Set hostname and IP addresses on ha1 and ha2
  * Set up keepalived between ha1 and ha2
* Change ip of port forwarding to ha proxy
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

* log into web02
* type ```nmtui```
* select edit a connection
  * Change IPv4 from automatic to manual
  * IP addr: 10.0.5.101/24
  * Gateway and DNS servers: 10.0.5.1
<img width="776" alt="Screen Shot 2023-02-06 at 11 13 17 PM" src="https://user-images.githubusercontent.com/60114072/217146601-93996c1b-b9f2-4afb-a44a-debc832c4f68.png">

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
set nat source rule 20 outbound-interface eth0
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
set nat source rule 20 outbound-interface eth0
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
show high-availability vrrp
commit
save
exit
show vrrp
```
![image](https://user-images.githubusercontent.com/60114072/215840349-12b0e1c5-e2b4-4ce5-8014-f0550e1ba389.png)

## Set hostname and IP addresses on ha1 and ha2
* Open ha1, 
```
hostnamectl set-hostname ha1-sarah
sudo nano /etc/netplan/*.yaml 
```
* Make the nano file match the image below
![image](https://user-images.githubusercontent.com/60114072/217123234-9f3d1708-3cb0-43ef-99af-87794d3c6c3d.png)

```
sudo netplan apply
```

* Open ha2, set hostname and IP address
```
hostnamectl set-hostname ha2-sarah
sudo nano /etc/netplan/*.yaml 
```
* Make the nano file match the image below
<img width="609" alt="Screen Shot 2023-02-06 at 10 38 37 PM" src="https://user-images.githubusercontent.com/60114072/217142334-be68d98c-f699-4517-8c1a-300a431fc8e8.png">

```
sudo netplan apply
```


## Set up keepalived between ha1 and ha2
* https://www.learnitguide.net/2021/11/configure-ha-cluster-using-keepalived.html
* On ha1
```
sudo apt update
sudo apt install -y haproxy
sudo nano /etc/haproxy/haproxy.cfg
```
* Paste the following at the end of the cfg file
```
frontend myweb
bind *:80
option tcplog
mode tcp
default_backend web-servers
backend web-servers
mode tcp
balance roundrobin
option tcp-check
server web01 10.0.5.100:80 check fall 3 rise 2
server web02 10.0.5.101:80 check fall 3 rise 2
```
* Save your nano file and do the following
```
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
sudo apt update 
sudo apt install -y keepalived
sudo nano /etc/keepalived/keepalived.conf
```
* Paste the following in the conf file
```
# Define the script used to check if haproxy is still working
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
# Configuation for the virtual interface
vrrp_instance VI_1 {
    interface ens160
    state MASTER # set this to BACKUP on the other machine
    priority 200        # set this to 100 on the other machine
    virtual_router_id 51
    smtp_alert          # Activate email notifications
    authentication {
        auth_type AH
        auth_pass myPassw0rd      # Set this to some secret phrase
    }
    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
10.0.6.10/24
    }
    # Use the script above to check if we should fail over
    track_script {
        chk_haproxy
    }
}
```

* Save your nano file and do the following
```
sudo systemctl restart keepalived
sudo systemctl enable keepalived
reboot
```

* On ha2
```
sudo apt update
sudo apt install -y haproxy
sudo nano /etc/haproxy/haproxy.cfg
```
* Paste the following at the end of the cfg file
```
frontend myweb
bind *:80
option tcplog
mode tcp
default_backend web-servers
backend web-servers
mode tcp
balance roundrobin
option tcp-check
server web01 10.0.5.100:80 check fall 3 rise 2
server web02 10.0.5.101:80 check fall 3 rise 2
```
* Save your nano file and do the following
```
sudo systemctl restart haproxy
sudo systemctl enable haproxy
sudo systemctl status haproxy
sudo apt update 
sudo apt install -y keepalived
sudo nano /etc/keepalived/keepalived.conf
```
* Paste the following in the conf file
```
# Define the script used to check if haproxy is still working
vrrp_script chk_haproxy {
    script "killall -0 haproxy"
    interval 2
    weight 2
}
# Configuation for the virtual interface
vrrp_instance VI_1 {
    interface ens160
    state BACKUP # set this to BACKUP on the other machine
    priority 100       # set this to 100 on the other machine
    virtual_router_id 51
    smtp_alert          # Activate email notifications
    authentication {
        auth_type AH
        auth_pass myPassw0rd      # Set this to some secret phrase
    }
    # The virtual ip address shared between the two loadbalancers
    virtual_ipaddress {
10.0.6.10/24
    }
    # Use the script above to check if we should fail over
    track_script {
        chk_haproxy
    }
}
```
* Save your nano file and do the following
```
sudo systemctl restart keepalived
sudo systemctl enable keepalived
reboot
```

* On ha1
```
cd /var/log
ss -4 -tlpn | grep 8080
```

## Demo Video Commands
* On xubuntu-wan
```
curl 10.0.17.115
curl 10.0.17.115
```
* On xubuntu-lan, open 4 new terminal windows, ssh into vyos1, vyos2, ha1, and ha2
```
~ Terminal 1
ssh vyos@10.0.17.25
~ Terminal 2
ssh vyos@10.0.17.85
~ Terminal 3
ssh champsuer@10.0.6.11
~ Terminal 4
ssh champsuer@10.0.6.11
```
* Bring down vyos1
```
~ Terminal 1 (vyos1)
show vrrp
~ Terminal 2 (vyos2)
show vrrp
~ Terminal 1 (vyos1)
poweroff
~ Terminal 2 (vyos2)
show vrrp
```
* On xubuntu-wan
```
curl 10.0.17.115
curl 10.0.17.115
```
* On xubuntu-lan, open a new terminal window ssh into web01, Bring down ha1
```
sudo root@10.0.5.100
sudo shutdown -h now
```
* On xubuntu-wan (web01 should not be up)
```
curl 10.0.17.115
curl 10.0.17.115
```
* On xubuntu-lan
~ Terminal 3 (ha1)
ip a
~ Terminal 4 (ha2)
ipa
~ Terminal 3 (ha1)
sudo shutdown -h now
~ Terminal 4 (ha2)
ipa
```
* On xubuntu-wan (web01 should not be up)
```
curl 10.0.17.115
curl 10.0.17.115
```

On xubuntu-wan, curl your vyos virtual IP address.  This should take you to the active web server via a fully redundant link.
Bring down the active router
Repeat the curl test
Bring down the active web server
Repeat the curl test
Bring down the active proxy server
Repeat the curl test
```












