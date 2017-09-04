**[>返回成员列表](Members)**
#### 2017/09/01
* mouser线下活动页内容修改；
* 与非，爱板头部内容修改；
#### 2017/08/31
*  [Git与SourceTree使用详细指南](http://blog.csdn.net/u011904605/article/details/51927003)

* 爱板网头部新增链接，修改文件整理；

频道|[文件](\\192.168.0.31\vhosts\www.eefocus.com\release\www\asset\theme-default\image)|样式|图片
-|-|-|-
爱板网PC端修改头部需要的文件（包含首页，资讯及详情，评测及详情，拆解及详情，专题及详情，资料及详情）|\\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\includes\eeb_login.php|\\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\css\topernew.css|\\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\images
爱板网移动端修改头部需要的文件（包含首页，经验，资讯及详情，评测及详情，拆解及详情）|\\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\plugins\wptouch-pro-3\themes\classic-redux\default\header-bottom.php|\\192.168.0.31\vhosts\www.eefocus.com\release\usr\theme\default\asset\css\article-mobile.css|\\192.168.0.31\vhosts\www.eefocus.com\release\www\asset\theme-default\image
小陆|男|92

* 

  * \\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\includes\eeb_login.php 头部文件

  * \\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\css\topernew.css 样式表

  * \\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\themes\eeboard\images 图片


* 爱板网移动端修改头部需要的文件（包含首页，经验，资讯及详情，评测及详情，拆解及详情）
（移动端使用的是非与网移动端的样式，需要到与非主站primary分支中去修改文件，与非测试环境中无权限的，需要到先到开发环境中去修改，再更新到测试环境）

  * \\192.168.0.37\dev\www.eeboard.com\wordpress\wp-content\plugins\wptouch-pro-3\themes\classic-redux\default\header-bottom.php 头部文件

  * \\192.168.0.31\vhosts\www.eefocus.com\release\usr\theme\default\asset\css\article-mobile.css 样式表

  * \\192.168.0.31\vhosts\www.eefocus.com\release\www\asset\theme-default\image 图片

***

* 爱板经验PC

  * \\192.168.0.37\dev\jingyan.eeboard.com\www\eeboard\views\common\_head.php 文件

  * \\192.168.0.37\dev\jingyan.eeboard.com\www\assets\css\topernew.css 样式

  * \\192.168.0.37\dev\jingyan.eeboard.com\www\assets\img 图片

* 爱板经验移动端（开发环境更改）---- 样式图片同PC端

  * \\192.168.0.37\dev\jingyan.eeboard.com\www\eeboard\views\common\_head.php 
  * 同PC端是同一个文件，在文件下半部分，需要修改样式名；

***

* 爱板论坛（开发环境更改）
  * \\192.168.0.37\dev\www.eeboard.com\bbs\template\eeb_style\common\header.htm;

* 爱板论坛移动端（开发环境更改）
  * \\192.168.0.37\dev\www.eeboard.com\bbs\template\eeb_style\mobile\common\header.htm
  * 样式和图片使用的是与非网的样式表，在文件中有引用地址。

* mouser北京站edm制作 1h
#### 2017/08/30
* TI网站轮播效果，布署到测试环境，申请测试；0.5h
* mouser线下活动页面的场地选择导航栏固定在头部效果修改; 1h
* 
#### 2017/08/29
* 为网站的header部分增加“小脚丫”网站链接；
  * 经讨论商城的头部因包含定制内容，与公共头部内容相差太多，暂不更换；
  * 替换爱板移动端头部
    * 爱板移动端的头部引用的是“与非网”的样式表文件，由于牵扯到两个站点的内容，各站点开发和测试环境内容不统一，
      需要在各个环境之间切换，查找文件，费了不少时间；
* mouser北京站内容修改
  * Cypress不参与演，需要将与他相关的内容删除；
* 树莓派尚未定搞，计划明天继续修改头部内容；
#### 2017/08/28
* 为网站的header部分增加“小脚丫”网站链接；
  * 第一站：爱板网：使用的是公共头部文件eeb_login.php；
    * 已完成：首页，资讯，资讯详情，评测，评测详情，拆解，拆解详情，
    * 专题及详情，资料及详情，论坛首页，活动列表，经验（每月之星和其它页面样式差别较大，另想他法）
    * 还有商城没有替换，商城和每月之星的样式和其它页面差别较大，明天再考虑一下怎么替换；
    * 明天如果顺利，爱板可以提交测试；
#### 2017/08/25
* mouser线上问题修改；
* 为各网站的header部分增加“小脚丫”网站链接；
  * 先熟悉各网站的文件结构；
  * 了解修改流程和方法；

#### 2017/08/24
* mouser北京站 2h；
* TI轮播图制作 2.5h
    * 要求：**兼容ie8，适配移动端，可滑屏切换**；（已完成，未布署，等运营提供图片，再正式布署）
* 树莓派未定稿；

#### 2017/08/23
* 调整TI移动端样式 2h
    * 导航菜单上，二级菜单文字较多，尝试多种排列方式后，小屏幕手机上文字仍会被截断，和运营沟通后，确定移动端不显示二级菜单。
    * 文章的操作按钮，根据大屏小屏分别做了调整；
* TI线上问题修改；
* mouser北京站制作 3h
    * 新建模板步骤：
        1. 先到37环境中新建文件，新建模板名称
        ```
        <?php
        /*
        Template Name: 2017年Mouser智造创新论坛北京站
        */
        ```
        2. 打开wordpress系统--创建页面--在”模板名称“中找到刚才新建的模板名称--修改title--修改url,完成；
    * 切记**在上海站、深圳站页面中增加北京站跳转链接，包括：导航链接，右侧图片链接**；
    * 增加链接后，需要阻止报名按钮事件冒泡；
    * 预计明天上午可以布署到测试环境。

#### 2017/8/22
* 修复TI网站的问题 4h
    * 与刘卓配合一起修复TI网站问题，合作很愉快，效率杠杠的。
* 例会    1h
    * 申请大尺寸显示器，可以将文档与开发环境分屏显示；
* 调整TI移动端样式
* 修复TI网站线上问题

#### 2017/08/21
* 1 TI2 2h
* mouser上海站新增深圳站跳转链接，
* mouser上1站文字修改；
* 修改TI bug 5h
