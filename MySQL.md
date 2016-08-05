mysql -u root -p

mysqldump --host=localhost -d --user=root --password=user01 --tab='.' --fields-terminated-by=',' warroom > /tmp/201601_data.txt

mysqldump --host=localhost --user=root --password=user01 --tab='.' --fields-terminated-by=',' warroom > /tmp/201602_data.txt

mysqldump -uroot -p -hlocalhost warroom warroom_data -t -q > /tmp/201603_data.txt
