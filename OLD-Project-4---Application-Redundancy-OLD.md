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

## Install mysql and mariadb
```
sudo apt-get update
sudo apt-get install mariadb-server
sudo apt-get install mysql-server
```
* Log into mariadb
```
sudo systemctl start mariadb
sudo mysql -u root -p
```
* Repeat on u2 and u3

## Creating a database
* on u1
* Make a database
* https://phoenixnap.com/kb/how-to-create-a-table-in-mysql 
```
CREATE DATABASE database_1;
SHOW DATABASES;
USE database_1;
CREATE TABLE recipes(
  name VARCHAR(255),
  description TEXT,
  ingredients TEXT
);
SHOW TABLES;
```
![image](https://user-images.githubusercontent.com/60114072/220403128-a0ea764a-3eb2-4494-9ad8-be16a019ff10.png)
![image](https://user-images.githubusercontent.com/60114072/220407149-9e2c096f-6757-4d70-9f4e-04324e3b15fb.png)

* Add recipe to recipes
```
INSERT INTO recipes VALUE ("Caprese", "Salad", "Mozzarella/Burrata Cheese, Heirloom Tomatoes, Balsamic Vinegar, Basil, Olive Oil, Salt, Pepper");
INSERT INTO recipes VALUE ("Cacip e Pepe", "Pasta", "Pasta, Parmigiano Reggiano, Pecorino Romano, Black Pepper, Olive Oil, Butter, Salt, Pasta Water");
SELECT * FROM recipes;
```
![image](https://user-images.githubusercontent.com/60114072/220411486-b4ef0bbd-bedc-4a60-acc1-a608fb52a79f.png)

* Repeat on u2 and u3

## Set up Clustering
* https://www.atlantic.net/vps-hosting/how-to-install-and-configure-mariadb-galera-cluster-on-ubuntu-18-04/
* https://mariadb.com/kb/en/getting-started-with-mariadb-galera-cluster/
* https://www.digitalocean.com/community/tutorials/how-to-configure-a-galera-cluster-with-mariadb-on-ubuntu-18-04-servers
* https://www.mogilowski.net/2020/06/04/installing-galera-cluster-with-mariadb/

* on u1
```
sudo apt install rsync
sudo nano /etc/mysql/conf.d/galera.cnf

mariadb.conf.d/60-galera.cnf
```
* Add the following lines to the nano file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.201"
wsrep_node_name="server1"
```

* on u2
```
sudo apt install rsync
sudo nano /etc/mysql/conf.d/galera.cnf
```
* Add the following lines to the nano file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.202"
wsrep_node_name="server2"
```

* on u3
```
sudo apt install rsync
sudo nano /etc/mysql/conf.d/galera.cnf
```
* Add the following lines to the nano file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.203"
wsrep_node_name="server3"
```
* Save and close the files

### Open the firewall on every server
* on u1, u2, u3
```
sudo ufw enable
sudo ufw status
sudo ufw allow 3306,4567,4568,4444/tcp
sudo ufw allow 4567/udp
```

###  Initialize the Galera Cluster
#### Stop MariaDB on All Three Servers
* on u1, u2, u3
```
sudo systemctl stop mysql
sudo systemctl status mysql
```

#### Bring Up the First Node
* on u1
```
sudo galera_new_cluster 
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

#### Bring Up the Second Node
* on u2
```
sudo systemctl start mysql
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```

#### Bring Up the Third Node
* on u3
```
sudo systemctl start mysql
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size';"
```



Steps:
1. Cluster DB
 - mariadb-server
 - clustering
  - native mysql/mariadb clustering
    or
  -galera clustering
2. HAProxy or keepalivd on u1, u2, and u3 to make cliuster redundant (aka single virutal IP)
  *:3306
3. Word press or some other tiered webapp























## Set up haproxy on mysql
* https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-mysql-load-balancing-3
* On u1
* To Prepare MySQL Servers
```
mysql -u root -p -e "INSERT INTO mysql.user (Host,User) values ('10.0.6.10','haproxy_check'); FLUSH PRIVILEGES;"
mysql -u root -p -e "GRANT ALL PRIVILEGES ON *.* TO 'root'@'10.0.6.10' IDENTIFIED BY 'password' WITH GRANT OPTION; FLUSH PRIVILEGES"
```
* Install MySQL Client
* on ha1
```
apt-get install mysql-client
mysql -h 10.0.5.201 -u root -p -e "SHOW DATABASES"
```
* Installing HAProxy
* on ha1
```
service haproxy
```

* Configuring HAProxy
* on ha1
```
nano /etc/haproxy/haproxy.cfg
```













-1.set up synchronized/redundant databases

mariadb postgress oracle

log in remotely using mysql
databases represented by a single ip address, associate it with a dif pot 5:20 min in video 1
wikijs, mediawiki
-set up clusters
-set up dns on web servers if using wordpress
-do not disable selinux
























OLD2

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

## Setting up Mariadb and Cluster Configuration
* https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/

### Installing MariaDB on All Nodes
* On u1
```
sudo apt-get update
sudo apt-get install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mysql_secure_installation

Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```
* Repeat on u2 and u3

### Configuring Galera Cluster
#### Configuring Node 1
* on u1
```
sudo nano /etc/mysql/conf.d/galera.cnf
```
* Add the following lines to the cnf file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.201"
wsrep_node_name="mariadb01"
```
* Save and close the file when you are finished.

#### Configuring Node 2
* on u2
```
sudo nano /etc/mysql/conf.d/galera.cnf
```
* Add the following lines to the cnf file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.202"
wsrep_node_name="mariadb02"
```
* Save and close the file when you are finished.

#### Configuring Node 2
* on u2
```
sudo nano /etc/mysql/conf.d/galera.cnf
```
* Add the following lines to the cnf file
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="10.0.5.203"
wsrep_node_name="mariadb03"
```
* Save and close the file when you are finished.

### Starting the Galera Cluster
#### Stop MariaDB on All Nodes
* on u1, u2, u3
```
sudo systemctl stop mariadb
sudo systemctl status mariadb
```

#### Start the First Node
* on u1
```
sudo galera_new_cluster
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

#### Start the Second Node
* on u2
```
systemctl start mariadb
sudo systemctl status mariadb
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

#### Start the Third Node
* on u3
```
systemctl start mariadb
sudo systemctl status mariadb
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

### Verify Replication
#### Create a Database and Table on the First Node
* on u1
```
mysql -u root -p
CREATE DATABASE classdb;
SHOW DATABASES;
USE classdb;
CREATE TABLE students (id int, name varchar(20), surname varchar(20));
SHOW TABLES;
INSERT INTO students VALUES (1,"vyom","patel");
INSERT INTO students VALUES (2,"raj","shah");
SELECT * FROM students;
```
<img width="192" alt="Screen Shot 2023-02-28 at 9 18 38 PM" src="https://user-images.githubusercontent.com/60114072/222028227-f5187e58-404a-44b2-9bd7-6b7444e74ba0.png">


#### Verify Replication on the Second and Third Node
* on u2
```
mysql -u root -p
SHOW DATABASES;
USE classdb;
SELECT * FROM students;
INSERT INTO students VALUES (3,"nisha","sharma");
SELECT * FROM students;
```
<img width="149" alt="Screen Shot 2023-02-28 at 9 19 40 PM" src="https://user-images.githubusercontent.com/60114072/222028361-9ce105cb-4212-462e-8c45-949ff3488f69.png">
<img width="180" alt="Screen Shot 2023-02-28 at 9 20 26 PM" src="https://user-images.githubusercontent.com/60114072/222028480-ad6d0467-1242-4db7-bf31-37b6306ddf1c.png">
<img width="187" alt="Screen Shot 2023-02-28 at 9 21 25 PM" src="https://user-images.githubusercontent.com/60114072/222028604-1d9371fd-15b6-432f-84dd-0a201a342379.png">

* on u3
```
mysql -u root -p
SHOW DATABASES;
USE classdb;
SHOW TABLES;
SELECT * FROM students;
```
<img width="215" alt="Screen Shot 2023-02-28 at 9 22 37 PM" src="https://user-images.githubusercontent.com/60114072/222028776-5e0a67a9-7c89-4622-8787-0e883fc6b21c.png">

## Set up haproxy
* https://severalnines.com/resources/whitepapers/mysql-load-balancing-with-haproxy/
* https://bobcares.com/blog/mysql-load-balancing-with-haproxy/
* https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-mysql-load-balancing-3
https://towardsdatascience.com/high-availability-mysql-cluster-with-load-balancing-using-haproxy-and-heartbeat-40a16e134691

### Set up HAproxy user on mysql
* On u1 (Enter your password where it says <PASSWORD>)
```
mysql -u root -p; CREATE USER 'haproxy_check'@'10.0.6.10'; FLUSH PRIVILAGES;
GRANT ALL PRIVILEGES ON *.* TO 'haproxy_root'@'10.0.6.10' IDENTIFIED BY '<PASSWORD>' WITH GRANT OPTION;flush privileges;
mysql -u root -p -e "SELECT User, Host FROM mysql.user"
```
![image](https://user-images.githubusercontent.com/60114072/223506494-707f26ce-e0e4-443f-8810-2d6e8ebae9dc.png)
* Repeat on u2 and u3

* On ha1 and ha2
```
sudo sed -i "s/ENABLED=0/ENABLED=1/" /etc/default/haproxy
service haproxy
sudo apt-get install mysql-client
sudo nano /etc/haproxy/haproxy.cfg
```
<img width="252" alt="Screen Shot 2023-03-02 at 7 35 44 PM" src="https://user-images.githubusercontent.com/60114072/222601759-887f98db-e291-40ee-b694-5b6f3cd2fe84.png">

* Paste the following at the end of the cfg file
```
listen mysql-cluster
bind *:3306
mode tcp
option mysql-check user haproxy_check
balance roundrobin
server mysql-1 10.0.5.201:3306 check fall 3 rise 2
server mysql-2 10.0.5.202:3306 check fall 3 rise 2
server mysql-3 10.0.5.203:3306 check fall 3 rise 2
```
* Save file and exit

* On u1, u2, and u3
```
ss tulpn
cd /etc/mysql
ls
grep -H "127.0.0.1" */*
sudo nano mariadb.conf.d/50-server.cnf
~change bind address to 0.0.0.0
~save and exit the file
sudo systemctl restart mysql
```

* on ha1 and ha2
```
sudo service haproxy start
service haproxy status
reboot
mysql -h 0.0.0.0 -u haproxy_check -e "SHOW DATABASES"
```
<img width="721" alt="Screen Shot 2023-03-07 at 2 12 06 PM" src="https://user-images.githubusercontent.com/60114072/223526578-75325b8c-3348-4dd3-b770-a18a188091ac.png">

## Testing Load Balancing and Failover
* on ha1 and ha2
```
mysql -h 0.0.0.0 -u haproxy_check -p -e  "show variables like 'hostname'"
mysql -h 0.0.0.0 -u haproxy_check -p -e  "show variables like 'hostname'"
mysql -h 0.0.0.0 -u haproxy_check -p -e  "show variables like 'hostname'"
```
<img width="875" alt="Screen Shot 2023-03-07 at 2 14 47 PM" src="https://user-images.githubusercontent.com/60114072/223527106-3a471df6-53b0-4460-956f-6c65d0b7d6b0.png">

### mysql on web01
* I tried the command above on web01 and was able to access mysql
<img width="912" alt="Screen Shot 2023-03-07 at 8 45 07 PM" src="https://user-images.githubusercontent.com/60114072/223598046-f4c2c0c4-7695-4fad-a6bf-d073ab18b7a9.png">

## Set Up Wordpress
* Open xubuntu-wan
```
sudo nano /etc/hosts
~ add 10.0.5.100    web-cluster.sarah.local
cat /etc/hosts
```
<img width="441" alt="Screen Shot 2023-03-07 at 9 07 36 PM" src="https://user-images.githubusercontent.com/60114072/223600994-a91cfb42-64f1-4bf1-b886-9b54f297e6e8.png">

### Installing Django
* https://pypi.org/project/django-mysql/
* https://www.geeksforgeeks.org/how-to-integrate-mysql-database-with-django/
* https://docs.djangoproject.com/en/4.1/ref/databases/
#### Step 1 — Creating the Database

* On xubuntu-wan
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install mysql-server php libapache2-mod-php php-mysql
sudo apt-get install mysql-server
mysql -u root
CREATE DATABASE blog_data;
SHOW DATABASES;
CREATE USER 'djangouser'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
GRANT ALL ON blog_data.* TO 'djangouser'@'localhost';
FLUSH PRIVILEGES;
exit
```
#### Step 2 — Creating a MySQL Option File
```
sudo apt install python3-pip
pip install django
sudo nano /etc/mysql/my.cnf
```
* Enter the following lines in the cnf file (replace your_actual_password with your password)
```
[client]
database = blog_data
user = djangouser
password = your_actual_password
default-character-set = utf8
```
* Save and exit the file
```
sudo systemctl daemon-reload
sudo systemctl restart mysql
```
#### Step 3 — Creating the Initial Django Project Skeleton
```
mkdir my_blog_app
cd my_blog_app
sudo apt install python3.10-venv
python3 -m venv env
. env/bin/activate
pip install django
django-admin startproject blog
cd blog
ls
```
<img width="516" alt="Screen Shot 2023-03-08 at 8 43 13 PM" src="https://user-images.githubusercontent.com/60114072/223893692-1f158cc1-05e1-430e-bc53-78e38be9b4fe.png">


#### Step 4 — Installing MySQL Database Connector
```
sudo apt install libmysqlclient-dev default-libmysqlclient-dev
pip install wheel
pip install mysqlclient
```
<img width="577" alt="Screen Shot 2023-03-08 at 8 45 01 PM" src="https://user-images.githubusercontent.com/60114072/223893946-0ca6a6d0-4f37-4784-af84-f54c860dc481.png">

#### Step 5 — Editing Settings
```
nano ~/my_blog_app/blog/blog/settings.py
```
* Change time zone from ``` 'UTC' ``` to ``` 'America/New_York '```
<img width="265" alt="Screen Shot 2023-03-08 at 8 46 27 PM" src="https://user-images.githubusercontent.com/60114072/223894180-3c91f7b5-3a3d-4ac2-a2f7-33e93f36b783.png">

* Go to the end of the settings.py file and add STATIC_ROOT:, under static_url add the following
```
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
```

* Scroll up and find ``` ALLOWED_HOSTS = [] ``` and add your web server ip addr
<img width="222" alt="Screen Shot 2023-03-08 at 8 49 41 PM" src="https://user-images.githubusercontent.com/60114072/223894673-593699fd-64b5-4988-945c-c634e7155832.png">
<img width="246" alt="Screen Shot 2023-03-08 at 9 06 24 PM" src="https://user-images.githubusercontent.com/60114072/223897124-c78d7f3f-8697-4474-ba26-ae0b78c770db.png">
<img width="479" alt="Screen Shot 2023-03-08 at 9 05 53 PM" src="https://user-images.githubusercontent.com/60114072/223897182-87826737-d6d5-4ea0-be96-b4094eedf4ed.png">


* Add ```import os``` above ```from pathlib import Path```
<img width="219" alt="Screen Shot 2023-03-08 at 8 53 15 PM" src="https://user-images.githubusercontent.com/60114072/223895245-d677fac6-684b-4fb9-92e9-fb8b0c196608.png">

* Next find the databases section (first image) and make the changes in the second image
<img width="419" alt="Screen Shot 2023-03-08 at 8 52 42 PM" src="https://user-images.githubusercontent.com/60114072/223895166-42545b7e-b942-4349-9456-e52c720499a4.png">
<img width="560" alt="Screen Shot 2023-03-08 at 11 48 00 PM" src="https://user-images.githubusercontent.com/60114072/223919859-b6ba2412-75e2-4267-98a6-91b087e7da6a.png">


* Changes written below
```
'ENGINE': 'django.db.backends.mysql',
    	'OPTIONS': {
        	'read_default_file': '/etc/mysql/my.cnf',
    	},
```

* Save and exit the file

```
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
```

#### Step 6 — Adjusting Firewall Settings
```
sudo ufw allow 8000
sudo ufw status
```

#### Step 7 — Testing MySQL Connection to Application
```
cd ~/my_blog_app/blog/
python manage.py runserver 10.0.6.10:8000
```










## Creating a php web app that connects to a remote mysql database
* on xubuntu-lan ssh to web01
```
ssh root@10.0.5.100
```

To make sure that your web server is properly configured to handle PHP files. You can check if PHP is installed and running on your server by creating a new PHP file with the following code:
```
cd /var/www/html
ls
sudo nano info.php
```
* Copy and paste the following in the index.pho
```
<?php
phpinfo();
?>
```


* Create a PHP file with the necessary HTML and PHP code to display a form for the user to enter their database credentials. Use the PHP mysqli_connect() function to connect to the remote MySQL database on port 3306.
```
cd /var/www/html
ls
sudo nano connect.php
```
* Copy and paste the following in the index.pho
```
// Replace the variables with your actual database credentials
$servername = "remote_server_name";
$username = "database_username";
$password = "database_password";
$dbname = "database_name";

// Create connection
$conn = mysqli_connect($servername, $username, $password, $dbname, 3306);

// Check connection
if (!$conn) {
    die("Connection failed: " . mysqli_connect_error());
}

// Execute a query
$sql = "SELECT * FROM table_name";
$result = mysqli_query($conn, $sql);

// Process the results
if (mysqli_num_rows($result) > 0) {
    while($row = mysqli_fetch_assoc($result)) {
        echo "ID: " . $row["id"]. " - Name: " . $row["name"]. "<br>";
    }
} else {
    echo "0 results";
}

// Close the connection
mysqli_close($conn);

```





```
<!DOCTYPE html>
<html>
<head>
    <title>Database Tables</title>
</head>
<body>
    <h1>Database Tables</h1>
    <ul>
        <?php
            // Database connection parameters
            $host = "localhost";
            $user = "root";
            $pass = "";
            $dbname = "my_database";

            // Connect to the database
            $conn = mysqli_connect($host, $user, $pass, $dbname);

            // Check connection
            if (!$conn) {
                die("Connection failed: " . mysqli_connect_error());
            }

            // Query to retrieve all tables
            $sql = "SHOW TABLES";
            $result = mysqli_query($conn, $sql);

            // Loop through the results and display each table name
            while($row = mysqli_fetch_array($result)) {
                echo "<li>" . $row[0] . "</li>";
            }

            // Close the database connection
            mysqli_close($conn);
        ?>
    </ul>
</body>
</html>
```

sudo yum install python-pip
pip install Flask mysql-connector-python

indexz.html

```
<!DOCTYPE html>
<html>
<head>
    <title>Database Tables</title>
</head>
<body>
    <h1>Database Tables</h1>
    <ul>
        {% for table in tables %}
        <li>{{ table }}</li>
        {% endfor %}
    </ul>
</body>
</html>
```


sudo nano app.py
```
from flask import Flask, render_template
import mysql.connector

app = Flask(name)

@app.route("/")
def index():
    # Database connection parameters
    host = "localhost"
    user = "root"
    password = ""
    database = "my_database"

    # Connect to the database
    connection = mysql.connector.connect(
        host=host,
        user=user,
        password=password,
        database=database
    )

    # Query to retrieve all tables
    cursor = connection.cursor()
    cursor.execute("SHOW TABLES")
    tables = [table[0] for table in cursor]

    # Close the database connection
    connection.close()

    # Render the HTML template with the list of tables
    return render_template("index.html", tables=tables)

if name == "main":
    app.run(debug=True)
```












mkdir public
cd public
sudo nano index.php
```

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="x-ua-compatible" content="ie=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Simple Database App</title>

    <link rel="stylesheet" href="css/style.css" />
  </head>

  <body>
    <h1>Simple Database App</h1>

    <ul>
      <li>
        <a href="create.php"><strong>Create</strong></a> - add a user
      </li>
      <li>
        <a href="read.php"><strong>Read</strong></a> - find a user
      </li>
    </ul>
  </body>
</html>
```

mkdir templates
cd templates
sudo nano header.php
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="x-ua-compatible" content="ie=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <title>Simple Database App</title>

    <link rel="stylesheet" href="css/style.css" />
  </head>

  <body>
    <h1>Simple Database App</h1>
  </body>
</html>
```

sudo nano footer.php
```
</body>
</html>
```

cd ../
(you should be in the public directory)


```
<?php include "templates/header.php"; ?>

<ul>
  <li>
    <a href="create.php"><strong>Create</strong></a> - add a user
  </li>
  <li>
    <a href="read.php"><strong>Read</strong></a> - find a user
  </li>
</ul>

<?php include "templates/footer.php"; ?>
```

sudo nano create.php
```
<?php include "templates/header.php"; ?><h2>Add a user</h2>

    <form method="post">
    	<label for="firstname">First Name</label>
    	<input type="text" name="firstname" id="firstname">
    	<label for="lastname">Last Name</label>
    	<input type="text" name="lastname" id="lastname">
    	<label for="email">Email Address</label>
    	<input type="text" name="email" id="email">
    	<label for="age">Age</label>
    	<input type="text" name="age" id="age">
    	<label for="location">Location</label>
    	<input type="text" name="location" id="location">
    	<input type="submit" name="submit" value="Submit">
    </form>

    <a href="index.php">Back to home</a>

    <?php include "templates/footer.php"; ?>
```

mkdir css
cd css
sudo nano style.css
```
label {
  display: block;
  margin: 5px 0;
}
```

cd ../
(you should be in the public directory)
sudo nano read.php
```
<?php include "templates/header.php"; ?>

    <h2>Find user based on location</h2>

    <form method="post">
    	<label for="location">Location</label>
    	<input type="text" id="location" name="location">
    	<input type="submit" name="submit" value="View Results">
    </form>

    <a href="index.php">Back to home</a>

    <?php include "templates/footer.php"; ?>
```


### Step 2: Initializing the database
cd ../../
mkdir data
cd data
sudo nano init.sql
```
CREATE DATABASE test;

  use test;

  CREATE TABLE users (
    id INT(11) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    firstname VARCHAR(30) NOT NULL,
    lastname VARCHAR(30) NOT NULL,
    email VARCHAR(50) NOT NULL,
    age INT(3),
    location VARCHAR(50),
    date TIMESTAMP
  );
```

cd ../
sudo nano install.php
```
$connection = new PDO("mysql:host=$host", $username, $password, $options);
```

sudo nano config.php
```
<?php

/**
  * Configuration for database connection
  *
  */

$host       = "localhost";
$username   = "root";
$password   = "";
$dbname     = "test";
$dsn        = "mysql:host=$host;dbname=$dbname";
$options    = array(
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
              );
```

sudo nano install.php
```
<?php

/**
  * Open a connection via PDO to create a
  * new database and table with structure.
  *
  */

require "config.php";

try {
  $connection = new PDO("mysql:host=$host", $username, $password, $options);
  $sql = file_get_contents("data/init.sql");
  $connection->exec($sql);

  echo "Database and table users created successfully.";
} catch(PDOException $error) {
  echo $sql . "<br>" . $error->getMessage();
}
```

chrome

localhost/install.php


### Step 3: Adding a new user

cd public
sudo nano create.php
```
<?php

/**
  * Use an HTML form to create a new entry in the
  * users table.
  *
  */


if (isset($_POST['submit'])) {
  require "../config.php";
  require "../common.php";

  try {
    $connection = new PDO($dsn, $username, $password, $options);

    $new_user = array(
      "firstname" => $_POST['firstname'],
      "lastname"  => $_POST['lastname'],
      "email"     => $_POST['email'],
      "age"       => $_POST['age'],
      "location"  => $_POST['location']
    );

    $sql = sprintf(
"INSERT INTO %s (%s) values (%s)",
"users",
implode(", ", array_keys($new_user)),
":" . implode(", :", array_keys($new_user))
    );

    $statement = $connection->prepare($sql);
    $statement->execute($new_user);
  } catch(PDOException $error) {
    echo $sql . "<br>" . $error->getMessage();
  }

}
?>

<?php require "templates/header.php"; ?>

<?php if (isset($_POST['submit']) && $statement) { ?>
  > <?php echo $_POST['firstname']; ?> successfully added.
<?php } ?>

<h2>Add a user</h2>

<form method="post">
  <label for="firstname">First Name</label>
  <input type="text" name="firstname" id="firstname">
  <label for="lastname">Last Name</label>
  <input type="text" name="lastname" id="lastname">
  <label for="email">Email Address</label>
  <input type="text" name="email" id="email">
  <label for="age">Age</label>
  <input type="text" name="age" id="age">
  <label for="location">Location</label>
  <input type="text" name="location" id="location">
  <input type="submit" name="submit" value="Submit">
</form>

<a href="index.php">Back to home</a>

<?php require "templates/footer.php"; ?>

```


### Step 4: Viewing and filtering users

cd ../
sudo nano public/css/style.css
```
table {
  border-collapse: collapse;
  border-spacing: 0;
}

td,
th {
  padding: 5px;
  border-bottom: 1px solid #aaa;
}
```

cd ../
sudo nano public/read.php
```
<?php

/**
  * Function to query information based on
  * a parameter: in this case, location.
  *
  */

if (isset($_POST['submit'])) {
  try {
    require "../config.php";
    require "../common.php";

    $connection = new PDO($dsn, $username, $password, $options);

    $sql = "SELECT *
    FROM users
    WHERE location = :location";

    $location = $_POST['location'];

    $statement = $connection->prepare($sql);
    $statement->bindParam(':location', $location, PDO::PARAM_STR);
    $statement->execute();

    $result = $statement->fetchAll();
  } catch(PDOException $error) {
    echo $sql . "<br>" . $error->getMessage();
  }
}
?>
<?php require "templates/header.php"; ?>

<?php
if (isset($_POST['submit'])) {
  if ($result && $statement->rowCount() > 0) { ?>
    <h2>Results</h2>

    <table>
      <thead>
<tr>
  <th>#</th>
  <th>First Name</th>
  <th>Last Name</th>
  <th>Email Address</th>
  <th>Age</th>
  <th>Location</th>
  <th>Date</th>
</tr>
      </thead>
      <tbody>
  <?php foreach ($result as $row) { ?>
      <tr>
<td><?php echo escape($row["id"]); ?></td>
<td><?php echo escape($row["firstname"]); ?></td>
<td><?php echo escape($row["lastname"]); ?></td>
<td><?php echo escape($row["email"]); ?></td>
<td><?php echo escape($row["age"]); ?></td>
<td><?php echo escape($row["location"]); ?></td>
<td><?php echo escape($row["date"]); ?> </td>
      </tr>
    <?php } ?>
      </tbody>
  </table>
  <?php } else { ?>
    > No results found for <?php echo escape($_POST['location']); ?>.
  <?php }
} ?>

<h2>Find user based on location</h2>

<form method="post">
  <label for="location">Location</label>
  <input type="text" id="location" name="location">
  <input type="submit" name="submit" value="View Results">
</form>

<a href="index.php">Back to home</a>

<?php require "templates/footer.php"; ?>
```