### 旧EDM发送系统  
#### 基本信息  
###### 后台访问网址： 
http://jsedu.eefocus.com/admin/newsletter  
* 可添加编辑发送任务、查看发送进度  
###### Edm 任务自动发送脚本  
      * 线上服务器（111），每隔 1 小时查询并开始执行当天待发送（草稿状态）的任务  
      * 1 */1 * * * /bin/bash /opt/vhosts/www.eefocus.com/scripts/edm/sendmail.all.sh > /dev/null  
      * 每个任务执行过程记录在文件 /var/log/scripts/edm/sendmail.{任务ID}.log 中  

#### 终止任务  
每个任务在发送过程中，在服务器上会产生两个进程，如任务ID为6040的：  
/bin/bash /opt/vhosts/www.eefocus.com/scripts/edm/sendmail.sh 6040
\_ /usr/local/php/bin/php /opt/vhosts/www.eefocus.com/main/admin/newsletter/Cron/do.php 6040  

###### 终止步骤  

* 在 Edm 后台查看或者其他方式确定任务 ID  
* 在发送服务器（111）上根据任务 ID，查找到相应的两个进程并杀掉  
* 任务终止后，不要在 Edm 后台把该任务的状态改为“草稿”，否则在下个定时任务触发点会继续执行该任务  
* 保持该任务不变，或者将发送时间改为很久的将来，或者删除  

