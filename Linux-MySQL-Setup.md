## Linux Database configuration
**To install MySQL refers to the wiki pages talking about your OS or check your OS's wiki**

### MySQL Configuration options:
```
sudo nano /etc/my.cnf.d/server.cnf
```
Inside `[mysqld]`
* `max_allowed_packet = 1000M`
* `key_buffer = 256M`

Inside `[mysqldump]`
* `max_allowed_packet = 1000M`

Restart MySQL:
```
sudo systemctl restart mariadb
```

### Setup:

```
cd sql
wget http://eve.alasiya.net/files/cruc/cru16-mysql5-v1.sql.bz2 -O - | bunzip2 > cru16-mysql5-v1.sql
cd utils
bash ./merge-ofic-updates.sh
```

### MySQL Permissions:
```
sudo mysql -u root -p
CREATE USER 'evemu'@'%' IDENTIFIED BY 'evemu';
GRANT USAGE ON *.* TO 'evemu'@'%' IDENTIFIED BY 'evemu' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;
CREATE DATABASE IF NOT EXISTS `evemu`;
GRANT ALL PRIVILEGES ON `evemu`.* TO 'evemu'@'%';
FLUSH PRIVILEGES;
EXIT;
cd ../ # you should be in sql/
mysql -u evemu -p
use evemu;
source cru16-mysql5-v1.sql;
source ofic-updates.sql;
source evemu_static-dump.sql;
source evemu_dynamic-dump.sql;
source prime_db.sql;
source liveupdates.sql;
exit;
```
** TODO: Validate the PI tables before adding to official documentation.**
      
### Check that the AUTO_INC value in the entity table is set to 140000000
```
mysql -u evemu -p
use evemu;
SHOW CREATE TABLE entity;
exit;
```

### Add your account into the DB
```
mysql -u evemu -p
INSERT INTO account (accountID, accountName, role, password, online, banned) VALUES(NULL, 'your_account_name', 5003499186008621056, 'your_password', 0, 0);
exit;
```

### You are now ready!
Edit `/server/etc/eve-server.xml` and fill DB creds (`evemu`/`evemu` by default)
