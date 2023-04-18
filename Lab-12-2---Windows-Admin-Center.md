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

## LAB - Windows Admin Center
* 💡Ok, we've seen this message enough in the last two years.  Let's see what the Windows Admin Center is all about.  Figure out how to install this on fs01
![image](https://user-images.githubusercontent.com/60114072/232805801-ca65df78-49cc-464f-835d-b6c445223c60.png)

* Open server manager on fs01, and click 'Get more info at aka.ms/WindowsAdminCenter
* From here, click Download Windows Admin Center link
![image](https://user-images.githubusercontent.com/60114072/232806858-506297ba-0259-46bb-b602-06dfbbd7f9ef.png)
* From here click download now
![image](https://user-images.githubusercontent.com/60114072/232807321-9d3b2d09-d6e8-47ca-8ea4-6910dc71bc90.png)
* Download Windows Admmin Center, go through the Wizard, select defaults
![image](https://user-images.githubusercontent.com/60114072/232808234-f5671511-2913-43f3-ad90-81e6326dcb2d.png)
* Open fs01.sarah.local in chrome
![image](https://user-images.githubusercontent.com/60114072/232810720-5b13a019-4bef-4972-8f4b-03733b28c447.png)

* Add ad01 and wks1 to Windows Admin Centre
  * https://learn.microsoft.com/en-us/windows-server/manage/windows-admin-center/use/manage-servers
  * To add ad01
    * Click Add, Select Add Server
![image](https://user-images.githubusercontent.com/60114072/232813297-3531faeb-e4f7-4bab-9368-1c3ce314960e.png)
    * Click Search Active directory and type ad01 into the search bar and select your ad box, click add
![image](https://user-images.githubusercontent.com/60114072/232813763-e0fcb9a0-fa70-4930-b717-164cccf2052a.png)
![image](https://user-images.githubusercontent.com/60114072/232813902-9845be29-2a1b-4252-9f28-ad237a3e4841.png)

  * To add wks1
    * Click Add, Select Add Windows PC
![image](https://user-images.githubusercontent.com/60114072/232814020-31ad5ed5-6477-4eb0-82d2-6f66af15c116.png)
    * Click Search Active directory and type wks1 into the search bar and select your wks box, click add
![image](https://user-images.githubusercontent.com/60114072/232814147-da341fd3-542a-4666-80f8-87bc649811ef.png)

## Deliverable 1.  Screenshot similar to the one below, showing three of your windows systems.
![image](https://user-images.githubusercontent.com/60114072/232814550-2ca7aa5d-8c86-4efc-9c3f-3d1a90755e13.png)

## Deliverable 2. Figure out how to add functionality to WAC that will allow us to manage AD and DNS  Provide screenshots similar to the two below
* Go to settings, click extensions
![image](https://user-images.githubusercontent.com/60114072/232816407-b2d252ec-7be3-4d76-b2ae-d0e6d473bd38.png)
* Select Active Directory the Select Install, Select DNS and select Install (between 'Available Extensions' and 'Name')
![image](https://user-images.githubusercontent.com/60114072/232816828-e7200202-3aca-4d45-83d4-afeb7a3b19bd.png)

* Active Directory
  * Click on ad01, select manage as, log in with your credentials, click on ad01 again and you will be led to the following page
![image](https://user-images.githubusercontent.com/60114072/232819032-2db42503-06fd-4fed-8839-d217839f2889.png)

* DELIVERABLE 2: 
* Under tools, Select Active Directory, select browse, click computers
![image](https://user-images.githubusercontent.com/60114072/232819538-5ecefa9f-03d0-4385-8f65-2013e002321e.png)

* Under Tools, Select DNS, you will be in forward lookup zones, click on sarah.local and a records tab will pop up
![image](https://user-images.githubusercontent.com/60114072/232823810-c3db7ca3-30a7-4be6-9f62-c74f1ff068c9.png)

## Deliverable 3.  Figure out how to invoke a remote powershell session with AD01 (MGMT01 in screenshot)
* Under tools, select powershell to invoke a remote session
![image](https://user-images.githubusercontent.com/60114072/232824436-e7caf2e1-68cb-4218-85d7-289c80b5249d.png)

## Deliverable 4:  Figure out how to deal with this error for wks1 and demonstrate your success by using the Remote Desktop Feature within WAC
* Click on Windows Admin Center in the top lefthand corner
* Click on wks1.sarah.local, you should get the error in the image below
![image](https://user-images.githubusercontent.com/60114072/232824938-cfecec7d-6187-48cf-a00a-bf8a3f198e05.png)

### To fix the error do the following,
* In AD01, do some group policy management 
* https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation#
* Launch the ad01 vm, click tools, select group policy management.
![image](https://user-images.githubusercontent.com/60114072/232828173-8ce39cdc-166d-46c4-976d-44687c88fb40.png)

* Right click the domain and choose 'Create a GPO...', name it Windows Admin Center GPO
![image](https://user-images.githubusercontent.com/60114072/232828427-599b2416-5a5e-42dd-9cd3-0ff42f4e905f.png)
![image](https://user-images.githubusercontent.com/60114072/232828714-c7536765-deea-4ec2-99f1-6fdfa4e58004.png)

#### Add a WMI Filer: https://server-essentials.com/support/wmi-filter-for-a-group-policy-that-queries-for-a-specific-version-of-windows-with-producttype
* Right click 'WMI Filters' and create a filter called Windows PCs
![image](https://user-images.githubusercontent.com/60114072/232830650-19fcc06e-6570-421e-a49c-595844db0a0f.png)

* Add a name and description, and click add
![image](https://user-images.githubusercontent.com/60114072/232831223-27d8cd80-a068-403d-89ab-9dfba4520978.png)

* Add the query to the window and click OK. ```select * from Win32_OperatingSystem where ProductType="1"```
![image](https://user-images.githubusercontent.com/60114072/232832266-be394de9-ef1a-4c5f-a301-213d570148c0.png)

* Click save
![image](https://user-images.githubusercontent.com/60114072/232832621-52133b73-b20e-4ce4-8a5f-fe4590e2631b.png)
![image](https://user-images.githubusercontent.com/60114072/232832772-308dc8ad-7397-4c5f-95fa-c38d7ea9a69c.png)

* Go to the Windows Admin Center GPO created earlier
![image](https://user-images.githubusercontent.com/60114072/232833651-0bccdc52-f481-4928-a327-b75873b9487b.png)

* Add 'Domain Users' and 'Domain Computers' to Security Filtering and set WMI Filtering to the ‘Windows PCs’ WMI Filter.
![image](https://user-images.githubusercontent.com/60114072/232832987-0477c5b8-9735-4824-841d-0c67d09843b8.png)
![image](https://user-images.githubusercontent.com/60114072/232832960-2a53bc66-45cf-49fa-b352-7eeae10882fb.png)
![image](https://user-images.githubusercontent.com/60114072/232833025-63b13512-cc60-4aa2-8952-d436fa1313c5.png)

* Remove Authenticated Users from the Windows Admin Center GPO, click ok, click ok again on the warning message
![image](https://user-images.githubusercontent.com/60114072/232834005-01af705d-2bb3-471f-9009-f1945597dfd3.png)

* Select the 'Delegation' tab, Select Add, Add Authenticated Users
![image](https://user-images.githubusercontent.com/60114072/232834599-d97c8abd-cd30-428e-af62-b7b0c2f16704.png)

* Give Authenticated Users read permissions, click ok
![image](https://user-images.githubusercontent.com/60114072/232834736-d6bc9882-4e9f-4070-bf96-88cb61260422.png)

* Right Click 'Windows Admin Center GPO', click edit
![image](https://user-images.githubusercontent.com/60114072/232835070-b11dc346-ad67-4e1c-8a7a-b086e73af136.png)

* Expand preferences, expand control pannel settings, select services hive, right click services, select new, select service
![image](https://user-images.githubusercontent.com/60114072/232835600-e5569b37-c9c4-4ea8-a271-9962714cece1.png)

* Edit the settings to look like the image below, click apply, click ok
![image](https://user-images.githubusercontent.com/60114072/232835968-d9f99ffd-fb01-4e4d-a7b5-4935a3aa8a6c.png)
![image](https://user-images.githubusercontent.com/60114072/232836086-1655443f-079a-4997-b37a-c55cdfafacf4.png)

* Now we need to Enable the predefined Windows Firewall rule for WinRM traffic. In the same Group Policy select Computer Configuration > Polices > Windows Settings > Security Settings > Windows Firewall with Advanced Security > Inbound Rules
![image](https://user-images.githubusercontent.com/60114072/232836722-27932495-4474-4c81-8e9a-baa55c1f3afb.png)

* Right click, select new rule
  * New Inbound Rile Wizard
    * Rule Type: Predefined: Windows Remote Management, select next
![image](https://user-images.githubusercontent.com/60114072/232837102-43ea1b35-647c-40cb-93e0-5a25262d7e66.png)

    * Predefined Rules: Only select second option, click next
![image](https://user-images.githubusercontent.com/60114072/232837284-5702d381-bd2e-4375-8d9a-d411b12f0fb5.png)

    * Action: Allow the connection, click finish
![image](https://user-images.githubusercontent.com/60114072/232837448-b3d3e078-56bf-4f56-a155-837ddf76d1db.png)
![image](https://user-images.githubusercontent.com/60114072/232837513-a7620359-e8ac-41d7-b8f5-a8b15bff8347.png)

* Exit the Group Policy Management Editor, and go back to Group Policy Management, Select the settings tab, here you can double check to make sure your settings were changed
![image](https://user-images.githubusercontent.com/60114072/232837891-84db3846-5bbe-4ac7-b48f-a7b2fbeffda6.png)
![image](https://user-images.githubusercontent.com/60114072/232838806-0369ffae-2e18-49d3-aa9d-f013e4aa6550.png)

* Open wks1, run a powershell as admin, run the following commands
```
gpupdate
Get-Service winrm
Get-NetFirewallRule -DisplayGroup 'Windows Remote Management' -PolicyStore ActiveStore -PolicyStoreSourceType GroupPolicy | Select DisplayName, Enabled
```
![image](https://user-images.githubusercontent.com/60114072/232839887-e67952f0-0151-445d-a02d-f0e32741cc57.png)

* Go back to fs01, retry connecting to wks1, log into the box with your sarah-adm@sarah.local domain credentials
![image](https://user-images.githubusercontent.com/60114072/232842110-6136ba3b-c08b-4847-9118-895fb07b8e85.png)

* Open wk1, select remote desktop tool and attempt to remote to wk1, you will get a message  saying remote connections arent allowed, to fix this click 'go to settings'
![image](https://user-images.githubusercontent.com/60114072/232843927-1304dad5-580d-4357-9744-3e21bfc27004.png)

* Click 'Allow remote connections to this computer', click save
![image](https://user-images.githubusercontent.com/60114072/232844174-011b04c3-cc7d-4c24-8452-3a6c500cdad7.png)

* Go back to the remote desktop tool and retry remoting

* DELIVERABLE 4: 
![image](https://user-images.githubusercontent.com/60114072/232844551-3ff0b972-fe8f-4609-a15c-cdd50a73ef6f.png)
