# Network Redundancy
* It is not uncommon to double the amount of equipment when addressing network, service and host redundancy.  You will note that you have two vyos systems (vyos1 and vyos2).  There are several ways to achieve redundancy, but VRRP is typically the choice when using vyos.  You will also note that you have a new version of VYOS than previously exposed to.  Some of the commands have changed such as gateway configuration.

* You have at your disposal, a few IP's on the SEC440-WAN and access to that network.
* Your very own LAN and OPT networks to do what you wish.  Consult the  [Network Assignments](https://docs.google.com/spreadsheets/u/0/d/1U-Z5782lk_AtCqzfND0rPV1MzNhMMXZSQ3lcWXZ58zY/edit) table for further details.

## References
* https://docs.vyos.io/en/latest/configuration/highavailability/index.html

-To do list
-Make sure network adapters are on the right nets
-Set passwords on the wan
-Set WAN ips correctly, set hostnames
-Set up xubuntu wan, SSH from xubuntu wan to vyos boxes in order to copy and paste commands

## xubuntu-wan configuration
* Click on the spinning icon in the top right-hand corner, click edit settings, select edit Wired connection 1, select IPv4 settings, click add, configure the following setting
![image](https://user-images.githubusercontent.com/60114072/212952427-793473b6-0366-45cd-930c-bca24f1374fb.png)
* Click save
* Open terminal ```ping 8.8.8.8``` to check internet connection
![image](https://user-images.githubusercontent.com/60114072/212952966-6c3248bb-e8b0-4846-a4ad-4b83d95f6f42.png)

## xubuntu-lan configuration
* Click on the spinning icon in the top right-hand corner, click edit settings, select edit Wired connection 1, select IPv4 settings, click add, configure the following setting
![image](https://user-images.githubusercontent.com/60114072/212954999-49a5541b-4448-497a-8ab0-558a67f01e1b.png)
* Click save

## vyos1 configuration
* On the vcenter homepage, click edit settings, change network adapter 2 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/212947150-3b08c203-224c-4a45-bbb2-9e3bdc550b3d.png)
* Log into vyos1 box
https://github.com/Sarah-F/SEC350-Tech-journal/wiki/Lab-01.1---Routing-and-DMZ
```
show interfaces
configure
set system host-name vyos1-sarah
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.25/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.2/24
# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
# Nat rules
configure
set nat source rule 10 description "NAT FROM WAN to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/212966627-a2fc035d-f93f-4c3a-a51a-dcd6141b10dd.png)

## vyos2 configuration
* On the vcenter homepage, click edit settings, change network adapter 2 to SEC440-01-LAN-sarah.fornaldes
![image](https://user-images.githubusercontent.com/60114072/212947516-426e13e8-a2e2-4925-aa06-8f95bab14adb.png)
```
show interfaces
configure
set system host-name vyos2-sarah
set interfaces ethernet eth0 description "To WAN"
set interfaces ethernet eth0 address 10.0.17.85/24
set interfaces ethernet eth1 description "To LAN"
set interfaces ethernet eth1 address 10.0.5.3/24
# Set default gateway and DNS server to SEC-350-Gateway Firewall (10.0.17.2), points WAN interface to the internet
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
show interfaces
# Nat rules
configure
set nat source rule 10 description "NAT FROM WAN to LAN"
set nat source rule 10 outbound-interface eth0
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 translation address masquerade
commit
save
show nat source rule 10
#Configuring DNS forwarding
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding system
set service ssh listen address 0.0.0.0
commit
save
show service
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/212970046-f9cec753-0e61-4788-a3b1-b17c1db3147b.png)

## Set up web01
### To reset root password
* Power on to web01, click e at the boot menu
* After you press ```e``` from keyboard you would see a lot of text which may be clipped as per the size of your screen.
* Search for the text ```rhgb quiet``` and replace it with ```init=/bin/bash```.
* Once done editing press ```ctrl+x``` and it will start booting with specified parameter. And you will get bash prompt.
* Now check the status of root partition by running ```mount | grep root``` on the single user mode.
* You may notice that root partition is reported to be 'ro' (Read Only). We need to have read-write permission on root partition to change the root password, to do so use the following command: ```mount -o remount,rw /``` then rerun the ```mount | grep root``` command to. ensure the changes were made
<img width="561" alt="Screen Shot 2023-01-22 at 2 34 40 PM" src="https://user-images.githubusercontent.com/60114072/213936362-d3f4ed9a-3603-4e21-8d20-ae1437876a92.png">

* Now you can change the root password by typing the passwd command. But that is not done. We need to relabel SELinux context. If we skip relabeling the whole SELinux context we would be able to login using using password. Type ```passwd root``` (your username), then enter. your new password twice. Then enter the following command ```# touch /.autorelabel```
* Reboot using the following command ```exec /sbin/init``` and login again to root account and see if everything works
<img width="608" alt="Screen Shot 2023-01-22 at 2 38 25 PM" src="https://user-images.githubusercontent.com/60114072/213936489-07b6b054-6eda-426f-9996-46a766475275.png">

### Configure web01 IP address:
* log into web01
* type ```nmtui```
* select edit a connection
  * Change IPv4 from automatic to manual
  * IP addr: 10.0.5.100/24
  * Gateway and DNS servers: 10.0.5.2
<img width="760" alt="Screen Shot 2023-01-22 at 3 23 28 PM" src="https://user-images.githubusercontent.com/60114072/213938535-a521bdf0-c4f0-4901-8d54-df2a32db6d66.png">
* Edit back to main menu of nmtui and select set system hostname, change hostname to web01-sarah

### Set up port forwarding, http to web01
* Go back to vyos1
```
configure
show nat destination
set nat destination rule 10 description "HTTP->WEB01 on LAN"
set nat destination rule 10 destination port 80
set nat destination rule 10 inbound-interface eth1
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 10.0.5.100
set nat destination rule 10 translation port 80
commit
save
show nat destination
```
* Repeat for vyos2

* Go back to web01 and ```ping 8.8.8.8```. to test connection to internet
<img width="492" alt="Screen Shot 2023-01-22 at 3 46 10 PM" src="https://user-images.githubusercontent.com/60114072/213939556-f9a730b4-7ed4-4bc8-92a1-6e45c329a13b.png">

### Two-Factor Authentication
* Do the following on web01
* https://ubuntu.com/tutorials/configure-ssh-2fa#1-overview
  * To install the Google Authenticator PAM module, Start a terminal session and type:
```
sudo apt install libpam-google-authenticator
```
  * Configuring SSH
    * To make SSH use the Google Authenticator PAM module, tyoe ```nano /etc/pam.d/sshd``` and add the following line to the file:
```
auth required pam_google_authenticator.so
```
    * Now you need to restart the sshd daemon using:
```
sudo systemctl restart sshd.service
```
    * Type ```nano /etc/ssh/sshd_config```, change ChallengeResponseAuthentication from no to yes, so this part of the file looks like this:
```
# Change to yes to enable challenge-response passwords (beware issues with
# some PAM modules and threads)
ChallengeResponseAuthentication no # CHANGE THIS TO YES

# Change to no to disable tunnelled clear text passwords
#PasswordAuthentication yes
```

https://www.techrepublic.com/article/how-to-set-up-two-factor-authentication-on-centos-7/ 



