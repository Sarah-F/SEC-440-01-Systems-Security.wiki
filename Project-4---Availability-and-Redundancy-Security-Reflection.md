# Project 4 - Availability and Redundancy Security Reflection

1a. When editing the haproxy.cfg file, the first block of text gets collapsed, all the tabs and new lines get deleted. If you are having issues running the ```mysql -h 0.0.0.0 -u haproxy_check -e "SHOW DATABASES"``` that may be the reason

1b. Ensure that your /etc/haproxy/haproxy.cfg file has the proper indentation, and if not fix it
* This is what the spacing/indentation should look link
<img width="949" alt="Screen Shot 2023-03-21 at 8 20 05 PM" src="https://user-images.githubusercontent.com/60114072/226770503-015967bb-3d7c-4be7-950c-5c8bc99ca248.png">


2a. After creating the clusters, I had issues running the ```mysql -h 0.0.0.0 -u haproxy_check -e "SHOW DATABASES"``` command as the bind-address was set to 127.0.0.1

2b. Run the following commands on u1, u2, and u3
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

3a. Depending on the syntax used to create the haproxy_check user, the account creation may be unsuccessful.

3b. I found that the command that worked for me was ```mysql -u root -p; CREATE USER 'haproxy_check'@'10.0.6.10'; FLUSH PRIVILAGES;```

4a. I was having trouble with wordpress, documentation on wordpress with mysql was lacking. Will update later.
