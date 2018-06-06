### Welcome to the starnotifier wiki!

**System**

* `vim /etc/default/keboard`
* `curl ipinfo.io/ip`
* `curl -s checkip.dyndns.org | sed -e 's/.*Current IP Address: //' -e 's/<.*$//'`
* `shutdown -h now`
* `shutdown -h 0`
* `systemctl start\restart\status myservice.service`
* `netstat -an`

# Services
**SSH**
`vi /etc/ssh/sshd_config`

**NMAP**
`nmap -PN -p theport theipaddr`

**WGET**
`yum install wget`

_MY SQL (MariaDB is a community-developed fork of the MySQL relational database management system)_

# Installation

_//The installation command adds the MySQL Yum repository to your system's //repository list and downloads the GnuPG key to check the integrity of the //software packages._

`yum localinstall mysql57-community-release-el7-{version-number}.noarch.rpm`

**check repo list**
`yum repolist enabled | grep "mysql.*-community.*"`

`wget http://repo.mysql.com/mysql57-community-release-el7.rpm`

`rpm -ivh mysql57-community-release-el7.rpm`

`yum install mysql-server`

# Configuration
`vi /etc/my.cnf` _Add skip-grant-tables under [mysqld]_

`systemctl restart mysqld`

`mysql -u root -p`

`mysql> flush privileges;`

`ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPassword';`

`vi /etc/my.cnf and remove/comment skip-grant-tables`

`systemctl restart mysqld`

`mysql -u root -p`

**Users Acces Configuration**
`GRANT ALL PRIVILEGES ON *.* TO ‘username’@’%’ IDENTIFIED BY 'password' WITH GRANT OPTION;`

`FLUSH PRIVILEGES;`

**FireWall**
`firewall-cmd --add-port=3306/tcp`

`firewall-cmd --permanent --add-port=3306/tcp`

**important**
_edit the file_ _/etc/mysql/mariadb.conf.d vim 50-server.cnf_
_and comment the line_ `bind_address=127.0.0.1`