# 测试环境192.168.2.82  
## 导出  
&nbsp;&nbsp; mysqldump -uroot -p -S /tmp/mysql-3306.sock --no-create-info --where "id > 1879176" molib sf_parts >molib-sf_parts-id-1879176-0212.sql  
&nbsp;&nbsp; mysqldump -uroot -p -S /tmp/mysql-3306.sock --no-create-info --where "id > 1875" molib sf_mfrs >molib-sf_mfrs-id-1875-0212.sql  
# 生产环境 192.168.0.81    
## 备份  
&nbsp;&nbsp;mysqldump -uroot -p -S /tmp/mysql-3309.sock molib sf_parts > molib-sf_parts.sql  
&nbsp;&nbsp;mysqldump -uroot -p -S /tmp/mysql-3309.sock molib sf_mfrs > molib-sf_mfrs.sql  
## 导入
&nbsp;&nbsp;mysql -uroot -p -S /tmp/mysql-3309.sock molib < molib-sf_mfrs-id-1875-0212.sql  
&nbsp;&nbsp;mysql -uroot -p -S /tmp/mysql-3309.sock molib < molib-sf_parts-id-1879176-0212.sql  
## 确认数据量  
mysql -uroot -p -S /tmp/mysql-3309.sock molib  
mysql> select max(id) from sf_parts;  
+---------+  
| max(id) |  
+---------+  
| 1916050 |  
+---------+  
1 row in set (0.00 sec)  

mysql> select max(id) from sf_mfrs;  
+---------+  
| max(id) |  
+---------+  
|    1908 |  
+---------+  
## 更新索引服务器 &nbsp;&nbsp;41    
indexer --rotate sf_part  
## 更新线下索引 &nbsp;&nbsp; 2.7  
indexer --rotate sf_part  

