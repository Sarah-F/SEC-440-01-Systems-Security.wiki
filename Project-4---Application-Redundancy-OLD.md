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