### TRUNCATE TABLE

[SQL Truncate Table](http://www.1keydata.com/tw/sql/sqltruncate.html)

### 有趣的例子：
SELECT employee_name

FROM employee

WHERE employee_location in

( SELECT employee_location

FROM employee

WHERE employee_name = "Joe")
     
參考網站：
     
[What is a self join? Explain it with an example and tutorial.](http://www.programmerinterview.com/index.php/database-sql/what-is-a-self-join/)