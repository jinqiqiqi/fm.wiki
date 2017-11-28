**测试步骤：**   
1.管理员账号登陆bbs，进入管理中心；  
2.查看目前bbs版本`Discuz! X2.5 R20120701`（后台首页->系统信息）；  
3.修改F:\docker\eefocus\DevOps\src\bbs-cirmall-com下的代码部署文件`deploy-local-bbs.bat`,  
将GIT_BRANCH设置为bbs升级的代码分支`eeboard-bbs-donglijun`；  
4.在后台查看当前的版本为`Discuz! X2.5 Release 20171001`;  
5.测试更新后的论坛各个功能点：  
### 前台：  
  * 发帖  
  * 回帖  
  * 编辑帖子（管理员/发帖者）  
  * 删除帖子
  * 翻页  
  * 搜索（查看搜索到的人或帖子）  
  * 设置
  * 消息提醒
  * 登陆注册   
### 后台：  
  * 审核贴子
  * 新增板块
  * 板块整理
  * 板块合并
  * 群发信息
  * 站点公告
  * 站点广告