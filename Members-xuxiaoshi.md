#### 2017/08/25
* 阿里云QA
    * 测试环境主站和文章页数据库迁移到阿里云
    * 由于阿里云主机配置问题迁移遇到一些麻烦
    	*  遇到mysql错误无法启动 可在my.cnf里添加innodb\_force\_recovery = 1然后重启，然后改回0再重启，不然无法update/insert。
    	*  sql文件太大
        * 通过给主机加swap区解决

```
set global net_buffer_length=1000000; --Set network buffer length to a large byte number 
set global max_allowed_packet=1000000000; --Set maximum allowed packet size to a large byte number
set global wait_timeout=60000;  
SET foreign_key_checks = 0; --Disable foreign key checking to avoid delays,errors and unwanted behaviour
source file.sql --Import your sql dump file
SET foreign_key_checks = 1; --Remember to enable foreign key checks when procedure is complete!
```

* 测试环境跳转客户网站
* puppet继续学习
* 所有站点拦路虎调整至13秒

#### 2017/08/28
* 周末eeboard白屏复盘排查 [[2017-08-26-爱板网无法访问]]
* 老主站后台厂商无法更新，经检查是3306没有开主从备份。但是发现数据一直到8月9号都是在从库上有的，所以怀疑是3306修改配置禁用了某些数据库的主从复制，但是没有重启生效，直到上次数据库服务器硬盘问题重启过后生效了。
* 压力测试。