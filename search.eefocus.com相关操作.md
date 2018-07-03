### 索引文章
* 通过定时任务执行文件加入阿里云的开放搜索索引
* 目前定时任务里有三种任务
  * add任务：添加索引
  * update任务：有些数据会变动，所以需要更新索引
  * cleanup任务：有些文章被删除，需要从索引中移除。
```
#### crontab for search.eefocus.com ####
#0 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/scripts/eefocusArticle.php
#10 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/scripts/eefocusBlog.php
#20 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/scripts/eefocusResource.php
0 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/eefocus_article/add
10 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/eefocus_blog/add
20 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/eefocus_resource/add
30 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/communities/add
40 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/eeboard/add
45 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/moore8/add
50 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/cirmall/add
55 * * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/yinglai/add

0 */3 * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/repair/cirmall update 0 99999
10 */3 * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/repair/moore8 update online 0 9999

5 */6 * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/repair/eeboard_thread_cleanup 0 0
5 */6 * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/repair/eefocus_communities_thread_cleanup 0 0
30 */5 * * * /usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/repair/eefocus_blog_cleanup update 0 999999

# remove deleted posts from aliyun open search
0 1 * * * /bin/bash /usr/local/script/eefocus_search_delete_posts.sh > /tmp/delete_posts_log.log
```
### 错误排查
* 如果遇到一段时间内文章没有被成功索引，可以尝试手动运行命令
```
/usr/local/php/bin/php /opt/vhosts/search.eefocus.com/www/index.php cli/cron/cirmall/add
```
* 如果遇到报错，比如显示“error”，有可能是阿里云存储满了，进阿里云后台调整一下。