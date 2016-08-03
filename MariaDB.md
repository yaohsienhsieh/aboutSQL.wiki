## CentOS 7 主要的 MySQL 變成 MariaDB 了

yum list | grep mysql

yum search mysql

Name and summary matches only, use "search all" for everything.

上面，找 MySQL，出現 mariadb

yum list | grep mariadb

yum -y install mysql

yum -y install mysql-server

service mysql restart

ls -a /usr/lib/systemd/system/mariadb.*

enable 會在作業系統啟動時，自動啟動服務

systemctl enable  mariadb

start, stop, restart 等參數操作服務，不會有訊息

systemctl start  mariadb

用 status 檢查服務狀態

systemctl status  mariadb

mysql

ps aux | grep mariadb

ps aux | grep mysql

設定 資料庫 root 的密碼

mysql_secure_installation

mysql -u root -p

防火牆相關命令

# firewall-cmd --state

# firewall-cmd --list-all

# firewall-cmd --list-interfaces

# firewall-cmd --get-service

# firewall-cmd --query-service service_name

# firewall-cmd --add-port=8080/tcp