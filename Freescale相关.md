##### 脚本在线上61.155.217.120上，通过crond每日定时执行两个脚本。  

######  生成数据脚本计划任务  

&nbsp;&nbsp;&nbsp; 1 2 * * * /bin/bash /pub/scripts/freescale-bbs/cron.sh 2>&1 >/dev/null  

###### FTP传输脚本计划任务  

&nbsp;&nbsp;&nbsp; 30 2 * * * /bin/bash /pub/scripts/freescale-bbs/push.sh 2>&1 >/dev/null  

###### 脚本内容  

###### !/bin/bash  
/pub/scripts/freescale-bbs/ftp.sh /pub/scripts/freescale-bbs/context/ eefocus/context eefocus_context_`date -d '-1 day' +%Y%m%d`.txt ftp1.freescale.com eefocus ")8Gl6v%0k"  
 /pub/scripts/freescale-bbs/ftp.sh /pub/scripts/freescale-bbs/topic/ eefocus/topic_total eefocus_topic_total_`date -d '-1 day' +%Y%m%d`.txt ftp1.freescale.com eefocus ")8Gl6v%0k"  

## 每月freescale月报邮件
* 在 61.155.217.120 上
* /usr/local/script/bbs_freescale.sh
* 可以在这个文件里添加收件人