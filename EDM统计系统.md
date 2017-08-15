### 基本信息  
日志统计基于老社区系统的访问日志，统计老社区各栏目的访问数据以及 Edm 的统计数据  

日志文件放在 192.168.2.8 上的 /data4/logs/ 目录下  
页面访问： http://stat.local.eefocus.com （host ip 为 192.168.2.8 或 114.112.79.138）  
代码在 192.168.2.8 上的 /home/xiaohui/logger/htdocs/ 目录下  
配置文件为代码目录下的 config.php  
数据库在 192.168.2.7 上的 mongdb  
###### 有关脚本  

脚本所在目录 /home/xiaohui/logger/Log/  
Cron/Run.php 定时任务，从服务器上下载日志、导入日志、统计数据  
运行后在 Cron/ 目录下生成当天的运行日志文件（如：run.20121114.log）  
1-op.php 清空某个日期的 Edm/Ads 统计数据  
修改脚本的最后一行，将日期改成相应的日期  
执行命令： /usr/bin/php5 1-op.php  
reset_log.php 重置某天的日志  
执行命令：/usr/bin/php5 reset_log.php 20150101  
过滤恶意访问数据  
  
Import/Edm.php (Line:31)    

### 主要流程  
