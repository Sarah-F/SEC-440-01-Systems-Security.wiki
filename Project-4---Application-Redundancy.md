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










## Creating a php web app that connects to a remote mysql database
* on xubuntu-lan ssh to web01
```
ssh root@10.0.5.100
cd /var/www/html
```
* https://www.taniarascia.com/create-a-simple-database-app-connecting-to-mysql-with-php/

### Build a PHP & MySQL CRUD Database App From Scratch
#### Step 1: Building the front end
##### Index page and template partials
* Run the following commands
```
mkdir public
cd public
sudo nano index.php
```
* in index.php, enter the following (filepath: /var/www/html/public/index.php)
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

* Navigate to ```10.0.5.100/public/index.php
<img width="400" alt="Screen Shot 2023-03-09 at 11 44 08 PM" src="https://user-images.githubusercontent.com/60114072/224225460-7276aff0-b22a-4639-994e-519b947b3779.png">

* Next run the following commands
```
mkdir templates
cd templates
sudo nano header.php
```
* in header.php, enter the following (filepath: /var/www/html/public/templates/header.php)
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

* Next run the following commands
```
sudo nano footer.php
```
* in footer.php, enter the following (filepath: /var/www/html/public/templates/footer.php)
```
</body>
</html>
```

* Next run the following commands
```
cd ../
sudo nano index.php
```
* in index.php, enter the following (filepath: /var/www/html/public/index.php)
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


##### Add a new user page
* Next run the following commands
```
sudo nano create.php
```
* in create.php, enter the following (filepath: /var/www/html/public/create.php)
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

* Next run the following commands
```
mkdir css
cd css
sudo nano style.css
```
* in style.css, enter the following (filepath: /var/www/html/public/css/style.css)
```
label {
  display: block;
  margin: 5px 0;
}
```
<img width="784" alt="Screen Shot 2023-03-09 at 11 49 26 PM" src="https://user-images.githubusercontent.com/60114072/224226109-e954e7d0-f665-4bd6-ae06-723229031467.png">

##### Query users page
* Next run the following commands
```
cd ../
sudo nano read.php
```
* in read.php, enter the following (filepath: /var/www/html/public/read.php)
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
<img width="380" alt="Screen Shot 2023-03-09 at 11 50 37 PM" src="https://user-images.githubusercontent.com/60114072/224226242-983004ed-3872-4ea5-a064-dc41d004f3ba.png">


#### Step 2: Initializing the database
* Next run the following commands
```
cd ../../
mkdir data
cd data
sudo nano init.sql
```
* in init.sql, enter the following (filepath: /var/www/html/data/init.sql)
```
CREATE DATABASE test1;

  use test1;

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

##### Using PDO to connect to a database
* Next run the following commands
```
cd ../
sudo nano install.php
```
* in install.php, enter the following (filepath: /var/www/html/install.php)
```
$connection = new PDO("mysql:host=$host", $username, $password, $options);
```

* Next run the following commands
```
cd ../
sudo nano config.php
```
* in config.php, enter the following (filepath: /var/www/html/config.php)
```
<?php

/**
  * Configuration for database connection
  *
  */

$host       = "localhost";
$username   = "root";
$password   = "";
$dbname     = "test1";
$dsn        = "mysql:host=$host;dbname=$dbname";
$options    = array(
                PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION
              );
```

* Next run the following commands
```
cd ../
sudo nano install.php
```
* in install.php, enter the following (filepath: /var/www/html/install.php) (you may need to delete some code already in the file)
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
<img width="546" alt="Screen Shot 2023-03-10 at 12 32 52 AM" src="https://user-images.githubusercontent.com/60114072/224231893-410b21ad-7eda-41b4-bde5-fb1cc5a87153.png">


##### Step 3: Adding a new user
* Next run the following commands
```
cd public
sudo nano create.php
```
* in create.php, enter the following (filepath: /var/www/html/public/create.php)  (you may need to delete some code already in the file)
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


##### Step 4: Viewing and filtering users
* Next run the following commands
```
cd css
sudo nano public/css/style.css
```
* in style.css, enter the following (filepath: /var/www/html/public/css/style.css)  (you may need to delete some code already in the file)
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

* Next run the following commands
```
cd ../
sudo nano public/read.php
```
* in read.php, enter the following (filepath: /var/www/html/public/read.php)  (you may need to delete some code already in the file)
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
<img width="863" alt="Screen Shot 2023-03-10 at 12 38 40 AM" src="https://user-images.githubusercontent.com/60114072/224232693-0d6c00ce-05af-4115-808c-abf64418d78c.png">
<img width="865" alt="Screen Shot 2023-03-10 at 12 39 46 AM" src="https://user-images.githubusercontent.com/60114072/224232827-e24f5c65-0278-402a-9900-1b40c12a2dea.png">


