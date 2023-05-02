# SELinux Deepdive
## Prerequisites
* On web01, do the following
* Ensure that httpd is running on one of your rocky servers (web01/02)
```
systemctl status httpd
```
![image](https://user-images.githubusercontent.com/60114072/234318801-4059d142-a83e-4bd9-b795-1e5189623fb6.png)

* Ensure that server has access to the Internet for updates etc.
```
ping google.com
```
![image](https://user-images.githubusercontent.com/60114072/234318884-3d1e34be-0e63-4ae9-965a-f49b3f5c49b7.png)

* Create a custom index page with your name and SEC-440 lab info
```
cd /var/www/html
nano index.html
~ Edit landing page to say "Sarah SEC-440"
```
* Open xubuntu-lan, in chrome navigate to the index page
![image](https://user-images.githubusercontent.com/60114072/234320307-dc9e3310-d0d1-48f0-93b8-5ec99f97b7ee.png)

* NOTE: you will need to use SSH later in lab and web01 and/or web02 may have google 2fa auth configured.  May need to disable temporarily (see /etc/pam.d/sshd and comment out line)
* Go back to web01
```
cd /etc/pam.d
nano sshd
~ comment out the last line
```
## Deliverable 1.  Provide a screenshot that shows you accessing your index page from a web browser on one of your xubuntu workstations.
![image](https://user-images.githubusercontent.com/60114072/234320227-ef1d72d2-7dc7-4a6a-8639-6660617cd521.png)

## SELinux Packages
* Install the following selinux related packages
```
sudo yum install policycoreutils policycoreutils-python-utils selinux-policy selinux-policy-targeted libselinux-utils setroubleshoot-server setools setools-console mcstrans
```

* Add the following users to your Rocky VM:
  * regularuser
  * switcheduser
  * guestuser
  * restrictedduser
```
useradd regularuser
passwd regularuser
useradd switcheduser
passwd switcheduser
useradd guestuser
passwd guestuser
useradd restrictedduser
passwd restrictedduser
```
![image](https://user-images.githubusercontent.com/60114072/234323943-5636b953-a2ab-40f1-bdca-fcf7af5cd455.png)

![image](https://user-images.githubusercontent.com/60114072/234324244-9b995d3e-dfde-43ac-8485-42d633b0371c.png)

## Deliverable 2.  What is the process domain for the sshd process? Take a screenshot with that domain highlighted.
```
ps -efZ | grep apache
```
![image](https://user-images.githubusercontent.com/60114072/234325731-af00551f-29f1-4f37-bf70-4836d264803d.png)

## Deliverable 3.  What is the selinux type for /var/www/html/index.html?  Take a screenshot with that type highlighted
```
cd /var/www/html
ls -lZ
```
![image](https://user-images.githubusercontent.com/60114072/234326607-c642b90c-9eaa-4dfd-bbfa-aa1c05abc12c.png)
* Copy /etc/redhat-release to /var/www/html 
```
cp /etc/redhat-release /var/www/html
```

## Deliverable 4.  Provide a screenshot similar to the one below
* Open xubuntu-lan again, navigate to ```10.0.5.6:80/redhat-release``` in chrome
![image](https://user-images.githubusercontent.com/60114072/234331422-77cd6165-5c73-43c1-a2e4-8595a02d29ca.png)

* Examine the original context type of /etc/redhat-release.  
## Deliverable 5.  What was it?  Based upon the copy operation, what can you conclude happens during a copy?
  * redhat-release contains information about the CentOS Linux distro. The copy operation moved to file to the /var/www/html folder and changed the file attributes to match its ne folder

* Create a file in your sudo user's home directory and move it to /var/www/html
  * In web01
```
cd
echo $USER $HOSTNAME > userhost.txt
cat userhost.txt
sudo mv userhost.txt /var/www/html
```
![image](https://user-images.githubusercontent.com/60114072/234332759-3a8599e3-bf35-433a-8015-87a37cc1525b.png)
![image](https://user-images.githubusercontent.com/60114072/234332835-14c7b39b-effc-474e-a397-402c83356a75.png)

* Navigate to the file in chrome ```10.0.5.6:80/userhost.txt```, you should get an error.
![image](https://user-images.githubusercontent.com/60114072/234333189-7d754490-b18b-4480-9284-0cf6bee89704.png)


## Deliverable 6.  
* 6a.  What is the selinux type associated with your moved file? 
  * The selinux type associated with the moved file is unconfined
  * In web01
```
cd /var/www/html
ls -lZ
``` 
![image](https://user-images.githubusercontent.com/60114072/234333542-68f3f1c3-f804-410e-80aa-7db2639c46ff.png)

* 6b.  What happens to the selinux context when you move a file?
  * The selinux context stayed the same during the move, the context only changes when copied

* Examine /var/log/httpd/error_log for any reference to your new file.
```
cd /var/log/httpd
cat error_log | grep userhost.txt
```
![image](https://user-images.githubusercontent.com/60114072/234334233-b41f9ed2-c763-4ae9-93c0-eda976ded31b.png)

* This is where things start to go sideways.  Everyone can read the file, including apache.  Why is the permission denied?

## Deliverable 7:  Examine /var/log/audit/audit.log or use the semanage techniques shown in the video for any reference to the unfortunate file.  What did you find?  
* Provide a screenshot of the relevant log entry.
```
cat /var/log/audit/audit.log | grep userhost.txt
```
![image](https://user-images.githubusercontent.com/60114072/234335276-4e2ea077-c303-4272-8e35-060e92e198ad.png)

* Make the fix using restorecon (might google this)
  * On web01
```
restorecon /var/www/html/userhost.txt
```
  * On xubuntu-lan, Navigate to the file in chrome ```10.0.5.6:80/userhost.txt```
* Provide another screenshot showing a successful browsing session to the file similar to this:
![image](https://user-images.githubusercontent.com/60114072/234335798-8e3c4508-ede9-4de7-8110-af611491495f.png)

## Enabling User Dirs.
* Figure out how to enable user directories for apache.  These changes will involve modification of SELinux Boolean parameters as well as changing/setting the context of directories and files.
* NOTE: Apache user directories allow access to files in the user’s home directory via a url like:
http://10.0.5.100/~argus/
* By default, it will want users to create a “public_html” folder in their home directory - and apache will look for an index.html file there.
* For example, if Apache userdir is set up, the url above will translate to the following file location: /home/argus/public_html/index.html

* In web01
* To enable user directories for Apache, you will need to follow these steps:
  * Install the necessary packages:
```
sudo yum install httpd mod_userdir
```
  * Edit the  /etc/httpd/conf.d/userdir.conf and uncomment the line that loads the mod_userdir module by removing the # symbol at the beginning of the line:
```
cd /etc/httpd/conf.d
nano userdir.conf
~ Comment out the following line: UserDir disabled
~ Add the following line underneath the line you just commented out: UserDir enabled
~ Uncomment the following line: UserDir public_html
```
![image](https://user-images.githubusercontent.com/60114072/235715349-1331e74c-3d2c-4f30-b179-be8ecf4c417e.png)

  * Create a public_html folder, then create an index page.
```
cd /home/regularuser
mkdir public_html
cd public_html
nano index.html
~ add the following test to the file "regularuser index page"
```

  * Modify SELinux Boolean parameters to allow user directories for Apache. Run the following command to allow Apache to read user directories:
```
sudo setsebool -P httpd_read_user_content 1
sudo setsebool -P httpd_enable_homedirs on

```
  * Change the SELinux context of the user's home directory to allow Apache to access it. 
```
sudo semanage fcontext -a -t httpd_sys_content_t "/home/regularuser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/switcheduser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/guestuser/public_html(/.*)?"
sudo semanage fcontext -a -t httpd_sys_content_t "/home/restrictedduser/public_html(/.*)?"
```
  * Set the correct permissions for the user's public_html directory:
```
chmod 755 /home/regularuser/public_html
chmod 755 /home/switcheduser/public_html
chmod 755 /home/guestuser/public_html
chmod 755 /home/restrictedduser/public_html
```

  * Restart the Apache service to apply the changes:
```
sudo systemctl restart httpd
```
* In xubuntu-lan
  * After completing these steps, users can access their public_html directory via the URL http://10.0.5.100/~username/ and Apache will look for an index.html file in the public_html directory.

## Deliverable 8.  Provide a screenshot similar to the one below that shows an index page served from the the home directory of regularuser.  Make sure to capture the directory and file permissions as well as current SELinux Enforcement, these changes should survive a reboot.
* Screenshot of index page + ssh into the regularuser and execute the command below
* In xubuntu-lan
```
ssh regularuser@10.0.5.100
ls -lRZ
```
![image](https://user-images.githubusercontent.com/60114072/235721620-5c39bab9-e77e-4cda-ae0d-f06687dc5c91.png)


## SELinux and SSH Ports
* In web01
* semanage can be used to list and modify SELinux settings. Adjust SELinux to change the allowed ssh port from 22 to 2222. 
```
sudo semanage port -a -t ssh_port_t -p tcp 2222
sudo systemctl restart sshd
semanage port -l | grep ssh
firewall-cmd --permanent --zone=public --add-port=2222/tcp
firewall-cmd --reload
cd /etc/ssh
nano sshd_config
~ find the line: #Port 22
~ Below that line add: Port 2222
~ save and exit
sudo systemctl reload sshd
```
![image](https://user-images.githubusercontent.com/60114072/235733870-480114b0-e59b-4f34-bbe3-06169b24c373.png)

Deliverable 9.  Provide screenshots showing an SSH connection from Xubuntu-LAN to rocky over port 2222.
* In xubuntu-lan
```
ssh regularuser@10.0.5.100 -p 2222
```
![image](https://user-images.githubusercontent.com/60114072/235736984-8f917760-895e-4d45-b8ac-2f66fe674014.png)

## Preventing su
![image](https://user-images.githubusercontent.com/60114072/235740860-3ae73c62-87a1-467c-8de8-bf1d259bcfb8.png)
![image](https://user-images.githubusercontent.com/60114072/235740900-3be98a83-636d-488c-bda4-7e0cbf1f06f2.png)
Note the semanage login command used to switch regular user from the unconfined user to the user_u selinux user.  Do this and then restart your ssh session as regularuser.  Attempt to switch to switcheduser.  

* On web01
```
semanage login -a -s user_u regularuser
```
* On xubuntu-lan
```
ssh regularuser@10.0.5.100 -p 2222
id -Z
su - switcheduser
```
![image](https://user-images.githubusercontent.com/60114072/235740728-2f613c70-ca31-470d-8fd2-1872edd3bd17.png)

## Deliverable 10:  Screenshot showing the selinux error in audit.log.  See if you can find at least two denied messages such as these (note 1003 shows the link between the event and regular user:
* On web01
```
cat /var/log/audit/audit.log | grep switcheduser | grep failed
```
![image](https://user-images.githubusercontent.com/60114072/235741837-e6692ea1-603c-4dc1-877d-19a711498c73.png)

## Guest User
* Figure out how to associate the guestuser account with the guest_u SELinux user.
* Provide a screenshot that shows the id -Z command run within a guestuser login
* On web01
```
semanage login -a -s guest_u guestuser
```
* On xubuntu-lan
```
ssh guestuser@10.0.5.100 -p 2222
id -Z
```
![image](https://user-images.githubusercontent.com/60114072/235743418-beb5afa4-a0fe-408b-a107-c960d99b9d9e.png)

* SELinux bools (Boolean, true/false settings) can be used to adjust SELinux settings.   The following booleans are associated with the guest_u SELinux user:
```
getsebool -a | grep guest
```
![image](https://user-images.githubusercontent.com/60114072/235743641-37e45666-98b2-448c-924a-77281eb3e987.png)

* As guestuser, create a bash script that outputs a friendly message:
* In xubuntu-lan, in ssh session to guest user
```
nano friendly.sh
~ Type the following in the terminal: "Hi, this is a friendly message from your guest!"
~ save and exit
chmod +x friendly.sh
./friendly.sh
```

* Figure out how to set the guest_exec_content flag to "off" and do so permanently.  This flag controls whether user's associated with guest_u can run executables.
* In web01
```
sudo setsebool -P guest_exec_content false
```
* In xubuntu-lan, in ssh session to guest user
```
ls
./friendly.sh
ls -l
```
![image](https://user-images.githubusercontent.com/60114072/235747924-475f5df5-35a7-42c4-b809-44f863baba18.png)

## Deliverable 11.  Find a log entry that shows that SELinux prevented the execution of the script.
* In web01
```
cat /var/log/audit/audit.log | grep friendly.sh
journalctl | grep friendly.sh
```
![image](https://user-images.githubusercontent.com/60114072/235748305-933961fc-26d7-42c9-b73d-a29d0f6cc53f.png)
![image](https://user-images.githubusercontent.com/60114072/235748555-73c840dc-02b7-48b3-8fff-8e20d11c83e8.png)

## Preventing sudo for a member of the wheel (sudoers) DAC group
*As root stop httpd
*add restricteduser to the wheel group
![image](https://user-images.githubusercontent.com/60114072/235749617-00744d05-66c5-4088-9b75-719921045a4a.png)

*Use sudo to restart httpd as restricteduser
```
systemctl stop httpd
systemctl status httpd
usermod -aG wheel restrictedduser 
~ exit, log in as restrictedduser
systemctl restart httpd
systemctl status httpd
```
![image](https://user-images.githubusercontent.com/60114072/235749470-67f46b9a-38e3-446b-bad3-7c9df11e43bd.png)

* Associate restricteduser to the user_u SELinux user.  Logout as the restricted user, login again and reattempt the restart of httpd.  This should fail.
* On web01 (logged in as root)
```
semanage login -a -s user_u restrictedduser
~ exit, log in as restrictedduser
id -Z
id
sudo systemctl restart httpd
```
![image](https://user-images.githubusercontent.com/60114072/235750667-343e2ae0-88fc-44d5-ad7f-167a0e70f4e2.png)
