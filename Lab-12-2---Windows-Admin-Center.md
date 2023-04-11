# Lab 12-2 - Windows Admin Center
## Pre-Lab Configuration:
* You have some new systems - please do the following:

### AD01
* Make sure system is on your LAN Network
![image](https://user-images.githubusercontent.com/60114072/231197954-c0ba9e7b-dfce-444a-9f1c-ca3ae2efa103.png)

* Before configuring Networking, use sconfig to turn updates to Manual
  * Open powershell, run as admin
```
sconfig
5
M
```
![image](https://user-images.githubusercontent.com/60114072/231199171-75fd8b60-8972-4254-add7-9629e2e147dc.png)

* Set Timezone to be EST
  * still in sconfig
```
sconfig
9
~ select EST
```
![image](https://user-images.githubusercontent.com/60114072/231199563-0dcc9621-91b6-464f-b421-2d82ac0e8d70.png)

* Set the Hostname to be AD01
  * still in sconfig
```
sconfig
2
~make hostname AD01
```

* IP is 10.0.5.5/24
  * tried sconfig but that didn't work.
  * Opened ```Control Panel```, Select ```Network and Internet```, Select ```Network and Sharing Center```, Select ```Change Adapter Settings```, Select ```Ethernet0```, Select ```Properties```, double click on ```IPv4```
![image](https://user-images.githubusercontent.com/60114072/231208411-1fc91670-b91c-447f-9056-f57ff0ec5111.png)

* Install AD/DS, providing a domain of yourname.local
  * Open server manager, click ```Manage```, select ```Add Roles and Features```
![image](https://user-images.githubusercontent.com/60114072/231203658-3f67c84d-9d96-4650-88ce-a54a692621ea.png)
![image](https://user-images.githubusercontent.com/60114072/231203819-3d99659a-99b4-4cd4-bd85-88daad4a2312.png)
  * Go with defaults for the rest of the wizard

  * Click on the yellow flag, finish post deployment set up
![image](https://user-images.githubusercontent.com/60114072/231208855-684b5ca0-8297-45bf-8ecc-416a2e689446.png)  
  * Go with defaults for the rest of the wizard

* DHCP is a good idea (On your LAN only), you can either integrate that within AD or on one of your linux lan systems
  * Open server manager, click ```Manage```, select ```Add Roles and Features```
![image](https://user-images.githubusercontent.com/60114072/231205500-d29f389c-38f5-4035-a30c-f39bd641003b.png)
  * Go with defaults for the rest of the wizard

  * Click on the yellow flag, Complete post deployment DHCP configuration, go with defaults

* Create a named Domain Admin and a named Domain User
  * In server manager, click on ```AD DS```, right click on ```AD01```, select ```Active Directory Users and Computers```
  * Open the sarah.local forest, right click on ```Users```, select ```new```, select ```user```
![image](https://user-images.githubusercontent.com/60114072/231213806-c514cafc-6c01-4d6d-8278-43af16462085.png)
  * Double click on the new user after creation to open the user properties box, click ```member of```, click ```add```, 
![image](https://user-images.githubusercontent.com/60114072/231215077-f693e23f-d468-4ba9-a970-17aeab81825f.png)
![image](https://user-images.githubusercontent.com/60114072/231215191-2c193249-5d39-4960-ad42-f7c6bee56b2d.png)
  * click apply

### FS01
* Make sure system is on your LAN Network
![image](https://user-images.githubusercontent.com/60114072/231212133-6abfe998-6bba-408c-9b88-bd4fe3095622.png)

* Before configuring Networking, use sconfig to turn updates to Manual
  * Open powershell, run as admin
```
sconfig
5
M
```

* Set Timezone to be EST
  * still in sconfig
```
sconfig
9
~ select EST
```

* Set the Hostname to be FS01
  * still in sconfig
```
sconfig
2
~make hostname FS01
```

* IP Address is 10.0.5.7
  * Opened ```Control Panel```, Select ```Network and Internet```, Select ```Network and Sharing Center```, Select ```Change Adapter Settings```, Select ```Ethernet0```, Select ```Properties```, double click on ```IPv4```
![image](https://user-images.githubusercontent.com/60114072/231219299-2d2cc358-80a0-443d-9628-bd79d987dfe2.png)

* Joined to yourname.local
  * In FS01, open control panel, select ```System and Security```, Select ```System```, in the Computer name, domain and work group settings section, click ```change settings```
![image](https://user-images.githubusercontent.com/60114072/231220618-5e56007d-711d-4da2-b2fa-1e8481adc3db.png)

### WKS1
* Make sure system is on your LAN Network
![image](https://user-images.githubusercontent.com/60114072/231212253-d1229db4-8d71-43df-ad8b-4cf2e8177ba3.png)

* Joined to your domain
  * Open ```Control Panel```, Select ```Network and Internet```, Select ```Network and Sharing Center```, Select ```Change Adapter Settings```, Select ```Ethernet0```, Select ```Properties```, double click on ```IPv4```
  * Open control panel, select ```System and Security```, Select ```System```, in the Computer name, domain and work group settings section, click ```change settings```, click the ```change``` button next to ```To rename this computer or change its domain or workgroup```

![image](https://user-images.githubusercontent.com/60114072/231223619-ad51aa84-5e65-4277-b8c7-d59a58c059c9.png)

![image](https://user-images.githubusercontent.com/60114072/231223321-e61bd6e3-862c-4e4b-9bc1-d35e4d8899b5.png)

* DHCP is a nice touch but not required
