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

 firewall-cmd --state

 firewall-cmd --list-all

 firewall-cmd --list-interfaces

 firewall-cmd --get-service

 firewall-cmd --query-service service_name

 firewall-cmd --add-port=8080/tcp

### MySQL 匯出匯入指令

[匯出]

mysqldump -u userid -e -p db_Name > xxxxx.sql

[有條件匯出]

mysqldump -u帳號 -p密碼 -h主機 資料庫 資料表 -w "sql條件" > 出輸路徑及檔案

例:

mysqldump -uroot -p123456 -hlocalhost -e AREA_UTF8 city -w "c_id<10 " > /home/web/a.txt

--no-create-info，-t

只導出資料，而不添加 CREATE TABLE 語句；如果導出格式為SQL語句，則只有insert into部分。

--no-data，-d

不導出任何資料，只導出資料庫結構

--quick，-q 

在導出大量資料很有用，強制從 MySQL Server 查詢取得記錄直接輸出，而不是取得所有記錄後存在記憶體中。

[匯入]

mysql -u userid -p [-h localhost] db_Name < xxxxx.sql

[匯出後立即匯入到另一台主機]

mysqldump -u [SOURCE_userid] -h [SOURCE_IP] -e -q --password=[SOURCE_PASSWORD] SOURCE_db_Name | mysql -u [DISTANCE_userid] --password=[DISTANCE_PASSWORD] -h [DISTANCE_IP] DISTANCE_db_Name