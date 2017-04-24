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
        - MariaDB [(none)]> create database test_db;
        - MariaDB [(none)]> create user 'db_user'@'%' identified by 'qwer1234';
        - MariaDB [(none)]> create user 'db_user'@'localhost' identified by 'qwer1234';
        - MariaDB [(none)]> flush privileges;
        - MariaDB [(none)]> grant all privileges on test_db.* to 'db_user'@'%';
        - MariaDB [(none)]> grant all privileges on test_db.* to 'db_user'@'localhost';