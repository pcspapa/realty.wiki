Set gabia infra

* OS : CentOS-7.x-x86_64
    * CPU : 1vCore
    * RAM : 1GB
    * Storage : 100GB
    * change password - passwd

* Domain
    - in gabia

* Mysql
    * yum install mariadb-server mariadb-devel
    * yum list installed | grep maria
    * vi /etc/my.cnf
        - character-set-server=utf8
        - collation-ser=utf8_general_ci
    * service mariadb start
    * mysqladmin password 
    * mysql -uroot
        - MariaDB [(none)]> create database office_wxxx;
        - MariaDB [(none)]> create user 'office_xxx'@'%' identified by 'xxxx';
        - MariaDB [(none)]> create user 'office_xxx'@'localhost' identified by 'xxxx';
        - MariaDB [(none)]> flush privileges;
        - MariaDB [(none)]> grant all privileges on office_wxxx.* to 'office_xxx'@'%';
        - MariaDB [(none)]> grant all privileges on office_wxxx.* to 'office_xxx'@'localhost';
    * systemctl enable mariadb.service

* Apache2
    * yum install httpd
    * systemctl enable httpd.service 
    * systemctl start httpd
    * vi /etc/httpd/conf/http.conf
        - ServerName office-w***.com
    * vi /etc/httpd/conf.d/vhost.conf

* Tomcat8
    * sudo systemctl restart tomcat
    * /etc/systemd/system/tomcat.service
        - set JAVA_OPTS -Dspring.profiles.active=dev'
        - sudo systemctl daemon-reload
    * /opt/tomcat
        - /logs