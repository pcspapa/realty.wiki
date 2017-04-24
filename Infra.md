Set gabia infra

* OS : CentOS-7.x-x86_64
    * CPU : 1vCore
    * RAM : 1GB
    * Storage : 100GB
    * change password - passwd

* Mysql
    * yum install mariadb-server mariadb-devel
    * yum list installed | grep maria
    * vi /etc/my.cnf
        - character-set-server=utf8
        - collation-ser=utf8_general_ci
    * service mariadb start
    * mysqladmin password 
    * mysql -uroot
        - MariaDB [(none)]> create database office_wide;
        - MariaDB [(none)]> create user 'office_dba'@'%' identified by '****';
        - MariaDB [(none)]> create user 'office_dba'@'localhost' identified by '****';
        - MariaDB [(none)]> flush privileges;
        - MariaDB [(none)]> grant all privileges on office_wide.* to 'office_dba'@'%';
        - MariaDB [(none)]> grant all privileges on office_wide.* to 'office_dba'@'localhost';
    * systemctl enable mariadb.service