###### 日志存放地点 192.168.2.8  

/data3/logs/相对目录下  
线上日志目录 61.155.217.120  

sftp updateuser@61.155.217.120 22  
/data/eefocuslog  
###### 出现没有统计数据  

vim /home/xiaohui/logger/Log 1-op.php 最后一行是错误日期  
执行 /usr/bin/php5 1-op.php  
/usr/bin/php5 reset_log.php 日期(20151218)  
/usr/bin/php5 /home/xiaohui/logger/Log/Cron/Run.php  
###### 如果执行完成还无数据,第三步更改执行  
/usr/bin/php5 /home/xiaohui/logger/Log/reset_data.php 20151218 2  