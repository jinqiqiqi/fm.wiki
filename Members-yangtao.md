**[>返回成员列表](Members)**

# Log Book
#### 20181008
* 例会
* Cirmall D5广告适配问题 --- 提交测试，已完成
* 教师大会页面制作及Banner --- PC端制作
***
#### 20180930
* Cirmall D5广告适配问题
    * 修改文件：`H:\github\datasheet5\Modules\d5\templates\service_ad.html`，增加移动端适配
    * 整理Wiki: [d5 测试、线上环境后台登陆及清除缓存](https://github.com/eefocus/datasheet5/wiki/d5-%E6%B5%8B%E8%AF%95%E3%80%81%E7%BA%BF%E4%B8%8A%E7%8E%AF%E5%A2%83%E5%90%8E%E5%8F%B0%E7%99%BB%E9%99%86%E5%8F%8A%E6%B8%85%E9%99%A4%E7%BC%93%E5%AD%98)
    * 修改电路城广告引入移动端适配
* ST社区新增底部通栏
    * 提示手动收藏，启用cookie 

#### 20180929
* 爱板评测频道搜索bug --- 修复二次搜索时跳转问题
* 参加三网合一技术栈分享会 --- 朱澍东
#### 20180928
* 摩尔吧网站微信变更
#### 20180927
* ADI商业项目EDM制作 --- 测试修改
* 摩尔吧网站微信变更 ---【首页】底部及【联系我们】底部更换；右侧悬浮框二维码更换
* 七牛资源域名更换 --- D5资源更替、电路城EDM资源交付由运营负责对应批量修改
#### 20180926
* 例会
* ADI商业项目EDM制作及测试修改
#### 20180925
* Digi-Key页面需求 --- 移动端制作及测试修改
***
#### 20180921
* [Digi-Key页面](http://dev.qa.moore8.com:3000/digi-key/activity)需求 --- pc端申请测试及修改
    * 新增九宫格抽奖
* ST roadshow深圳场时间变更通知 --- 取消变更通知
* [TE工博会活动页面设计](http://www.eefocus.com/activity/teConnectivity/ciifdraw?from=moore8)需求更改
    * 主要新增了用户可查询中奖信息及新用户的表单是否已填写，如未填写添加了可再次填写的入口
    * 测试出现的主要问题：由于使用了统一的弹窗，所以在不同情况下绑定给确认按钮的不同事件，导致点击事件错位
    * 解决：单独分离出来，每次绑定事件前先取消绑定事件
#### 20180920
* Digi-Key页面需求 --- 制作
#### 20180919
* Digi-Key页面需求 --- 准备工作
* 制作edm分享会[从零制作edm邮件，需要了解的一些规则](https://github.com/eefocus/DevOps/wiki/%E4%BB%8E%E9%9B%B6%E5%88%B6%E4%BD%9Cedm%E9%82%AE%E4%BB%B6%EF%BC%8C%E9%9C%80%E8%A6%81%E4%BA%86%E8%A7%A3%E7%9A%84%E4%B8%80%E4%BA%9B%E8%A7%84%E5%88%99)
#### 20180918
* 爱板首页侧边二维码替换 --- 爱板首页、经验频道、商城
#### 20180917
* 例会
* 直播活动模板优化需求更改
* ST roadshow深圳场时间变更通知 --- 官网及社区添加cookie
***
#### 20180914
* [IADC项目页面制作](http://www.moore8.com/campaign/index/iadc2018) --- 移动端制作，已上线
#### 20180913
* [IADC项目页面制作](http://dev.qa.moore8.com:3000/campaign/index/iadc2018) --- 申请测试
* 凌力尔特社区10月份banner着陆页投放
#### 20180912
* 爱板首页侧边二维码替换
    * 首页及其他：通用底部更换，设置`initOptions`属性即可：`eef_qrcode.init(initOptions);`
    * 经验频道通过后台配置即可
* IADC项目页面制作准备
#### 20180911
* 关于制作edm分享会的资料准备
* 爱板网资讯频道bug修复 --- 1. 经验频道搜素框兼容Mac；2.直播课堂样式丢失
#### 20180910
* 例会
* 关于制作edm分享会的资料准备
***
#### 20180907
* [TE工博会活动页面设计](http://www.eefocus.com/te_connectivity/ciif) --- 已上线
* [NI页面](http://www.eefocus.com/activity/NiTec)制作需求 --- 已上线

#### 20180906
* NI页面制作需求 --- 制作完成、申请测试
* TE工博会活动页面设计 --- 需求更改
* 参加朱澍东的运营后台权限设计讨论
#### 20180905
* NI页面制作需求 --- 新增抽奖环节
#### 20180904
* 爱板seo问题修复 
    * 论坛首页tdk: `header_common.htm` ，进入管理员后台设置：`http://www.eeboard.com/bbs/admin.php`
    * 编辑专题：`http://www.eeboard.com/bbs/portal.php?mod=portalcp&ac=topic&topicid=2`
    * `{if empty($nobbname)},$_G['setting']['bbname']{/if}`
#### 20180903
* 例会
* 摩尔吧套餐模板移动端制作 --- 上线
* ADI直播edm制作 --- 申请测试
***
#### 20180831
* 摩尔吧套餐模板移动端制作 --- 测试修复
* 摩尔吧版权声明部分文字更新
* TE工博会活动页面设计 --- 需求更改、主要统一了活动通用底部备案信息
#### 20180830
* 摩尔吧套餐模板移动端制作
#### 20180829
* 摩尔吧套餐模板移动端制作
#### 20180828
* 摩尔吧套餐模板移动端制作
* 摩尔吧套餐模板PC端线上bug修复
* 参加三网合一技术栈分享
#### 20180827
* 例会
* [TE工博会活动页面设计](http://www.eefocus.com/te_connectivity/ciif) --- 移动端制作、测试修复
***
#### 20180824
* TE工博会活动页面设计 --- 申请测试、测试修复、移动端制作
    * 关于本次活动，主要建立在之前的[TE活动](http://www.eefocus.com/te_connectivity/solution02)模板基础上，代码布局结构，文件引入比较多，功能虽然都是比较常用，但是细节判断比较繁多，需要花费一定时间去组织、梳理
#### 20180823
* TE工博会活动页面设计 --- PC端制作
#### 20180822
* TE工博会活动页面设计 --- PC端制作
* 参加设计分享学习理论篇（2）
#### 20180821
* TE工博会活动页面设计
    * 开发环境url：`http://www.eefocus.com/activity/teConnectivity/ciif`
    * 线上环境url：`http://www.eefocus.com/te_connectivity/ciif`
* 爱板商城微信支付 + logo跳转问题 --- 已上线
#### 20180820
* 例会
* 爱板商城微信支付 --- 需求更改
* 查看并关注[开发环境适配HTTPS #67](https://github.com/eefocus/DevOps/issues/67)
***
#### 20180817
* 罗姆社区排版细节修改 --- PC、移动new字样调节
* 以往issues修复
#### 20180816
* 爱板网评论区修改意见 --- 测试修复、上线
#### 20180815
* 爱板网评论区修改意见 --- 对于评论回复作进一步的需求优化
    * 取消了重新编辑功能，取消了js控制回复者关键字，改成从后端判断加入，防止功能点出错
#### 20180814
* 注册流程优化 --- 测试修复
#### 20180813
* 例会
* 注册流程优化 --- 移动端制作
* 与非页头改动需求 --- nxpic社区头部不能登录，以及登陆完后头部样式错误问题
***
#### 20180810
* 注册流程优化
* 凌力尔特社区9月份banner制作 --- 添加着陆页
#### 20180809
* 注册流程优化
    * `..\usr\custom\module\user\template\front\register-index.phtml` 
#### 20180808
* 爱板网评论区修改意见 --- 测试修复，已上线
    * [爱板资讯正文评论区改版及布局整理Wiki](https://github.com/eefocus/eeboard/wiki/%E7%88%B1%E6%9D%BF%E8%B5%84%E8%AE%AF%E6%AD%A3%E6%96%87%E8%AF%84%E8%AE%BA%E5%8C%BA%E6%94%B9%E7%89%88%E5%8F%8A%E5%B8%83%E5%B1%80%E6%95%B4%E7%90%86)
#### 20180807
* 爱板网评论区修改意见 --- 测试修复
#### 20180806
* 例会
* 爱板网评论区修改意见
***
#### 20180803
* 爱板网评论区修改意见
#### 20180802
* 与非页头改动需求线上问题修复
* 爱板网评论区修改意见
    * 查看源码，梳理逻辑关系
    * 嵌套改版样式---由于环境加载太慢，现在本地模拟，后期加载到环境
#### 20180801
* 爱板网评论区修改意见 
#### 20180731
* 例会
* 爱板网评论区修改意见
* 与非页头改动需求
    * 截止目前与非网、爱板网、电路城、摩尔吧以及各自的社区和论坛均已替换完毕
    * 电路城、摩尔吧等保留了之前的一行排版
    * IE8 hack、线上问题修改等
#### 20180730
* 与非页头改动需求之 __电路城+论坛__
    * `..\cndzz\src\views\_entrance.ejs`
    * 在之前的基础上新增了技术交流群，其他并未做全部替换
* 与非页头改动需求之 __摩尔吧__
***
#### 20180727
* 与非页头改动需求之 __爱板经验频道__
    * primary测试代码在`\\192.168.0.21`下，experience测试代码在`\\192.168.0.60`下 
    * `\\192.168.0.60\public\jingyan.eeboard.com\www\eeboard\views\common`下新建头部通用文件`_top-bar.php`
* 与非页头改动需求之 __爱板论坛__
    * `..\bbs\template\eeb_style\common\header.htm` && `header_new.htm` 
#### 20180726
* [主站及全站通用头部持续优化](https://github.com/eefocus/deploy/projects/8)
#### 20180725
* 与非页头改动需求之 __爱板__
    * 首页：`..\wp-content\themes\eeboard\header_h.php`
    * `eeb_login.php`修改登录注册模块与主站保持一致，但是没有用户头像，引入了一张默认头像
    * 解决社区论坛样式冲突及其他问题[社区论坛 #2031](https://github.com/eefocus/deploy/issues/2031)
#### 20180724
* 例会
* 与非页头改动需求之 __主站社区+社区论坛__
    * 由于各个社区都有单独的一个`../template/layout-front.phtml`，修改头部内容需要各个单独处理，所以在theme下建立了通用头部文件`../theme/commons/top-bar.phtml`，删除多余代码
    * 更新了登录注册`system-user-bar`，路径：`..\usr\custom\module\system\template\block\user-bar.phtml`
    * 社区主题引用：microchip.eefocus.com -> `atmel`，www.stmcu.org -> `stm_new`，adi.eefocus.com -> `adi`，analog.eefocus.com -> `default_community`
    * 论坛也是类似于社区，将他们单独拎出来`..\www\module\forum\template\commons\top-bar-forum.phtml`
    * 各个论坛引入通用头部：`<!--{eval include '/opt/vhosts/sns.eefocus.com/release/www/module/forum/template/commons/top-bar-forum.phtml';}-->`
#### 20180723
* 与非页头改动需求
    * 制作了全站通用与非二维码js接口：`\\192.168.0.31\vhosts\www.eefocus.com\release\usr\theme\eefocus\asset\js\eefocusWXCode.js`
    * 引入方式：`<script id="wxCodeScript" src="http://www.eefocus.com/asset/theme-eefocus/js/eefocusWXCode.js?v=2018-<?php echo time(); ?>&title=技术交流群&desc=添加小编微信，我们会将你拉到相应的技术讨论群&wxcode=code-eefocus&img_width=138&img_height=138" type="text/javascript"></script>`
    * 首次放在了sso、search等进行测试，并通过测试
***
#### 20180720
* 主站设计技巧栏目页优化---申请测试、已上线
* 与非页头改动需求
    * 主站除sso、search页等均已上线
    * 其他站考虑到要更换二维码，将制作js接口，将通用的一些东西挂靠在主站，方便统一调节，以及后期迁移

#### 20180719
* 与非页头改动需求
    * sso分之下需要修改 
* 主站设计技巧栏目页优化---移动端添加
#### 20180718
* 与非页头改动需求---确认是全站通用，暂主要测试主站内容
    * 为了方便后期`https`协议更换，删除了页面头部中固定的`http:`协议，使之能够自动识别
* OpenHW社区大赛banner需求更改
* 主站设计技巧栏目页优化---PC端添加

#### 20180717
* 凌力尔特社区8月份banner制作---添加着陆页
#### 20180716
* 直播活动模板优化需求
* 主站新增资料下载频道和相关功能
    * 移动端测试修复，已上线，需要PC端安装成功，再开放入口 
***
#### 20180712
* 主站新增资料下载频道和相关功能
    * PC端申请上线，线上安装失败
    * 移动端申请测试
* 与非页头改动需求---主站后台已设置为可配置
#### 20180711
* 主站新增资料下载频道和相关功能
    * 移动端模板完善 
#### 20180710
* 例会
* 主站新增资料下载频道和相关功能
    * 测试修复[Issues](https://github.com/eefocus/deploy/milestone/40) 
    * 移动端模板填充
    * 主要模板：`\\192.168.0.31\vhosts\www.eefocus.com\release\usr\theme\eefocus\template\layout-document.phtml`
    * 各个详情文件`..\usr\custom\module\document\template\front\`下的`article-m.phtml`、`acticle-detail-m`、以及`list-index-m`
#### 20180709
* 主站文章系统bug
* 与非页头改动需求---已制作完毕，需要更新至各个分支
***
#### 20180706
* 主站新增资料下载频道和相关功能
    * 移动端制作 
* 请假3h
#### 20180705
* 主站新增资料下载频道和相关功能---PC端申请测试
#### 20180704
* 主站新增资料下载频道和相关功能---首页
#### 20180703
* 例会
* 主站新增资料下载频道和相关功能
    * 制作列表页、以及右侧新增的【最新资料】、【经典资料】以及列表详情页
    
#### 20180702
* 爱板商城评论区展示异常修复
    * 链接内容过长，部分浏览页面中无法折行
* 爱板论坛活动中移动端下的【我要参加】---申请测试，申请上线
***
#### 20180629
* 与非网工程师节活动名单公布需求
* 爱板论坛活动中移动端下的【我要参加】
    * 缺少许多组件函数 
#### 20180628
* 爱板论坛活动中移动端下的【我要参加】，点击无效，查看原因，新建调取的相关文件
    * 新建`static/js/common-mobile.js` 
    * Issues：[https://github.com/eefocus/deploy/issues/1988](https://github.com/eefocus/deploy/issues/1988)
#### 20180627
* 网站底部信息完善
    * 备案信息ICP备案号修改
* 与非迁移通知
    * 删除各个网站PC、移动端添加网站迁移提示信息 
* 完善调查表单模块功能
    * 爱板论坛中的【我要参加】 ，点击无效，经查看，爱板模板问题，与本次leads模板修改并没有直接关系
#### 20180626
* 网站底部信息完善
    * 主要是eefocus.com的备案信息修改
* 与非迁移通知
    * 各个网站PC、移动端添加网站迁移提示信息 

#### 20180625
* 直播活动模板优化需求 --- 更换0710直播链接
* 主站新增资料下载频道和相关功能

***
#### 20180622
* 完善调查表单模块功能
    * iframe访问父页面DOM导致跨域问题：由于iframe子页面获取父页面的元素 `window.parent.document.getElementById('aq_outside_myform')`，发生了如下错误：`Uncaught DOMException: Blocked a frame with origin "http://www.eefocus.com" from accessing a cross-origin frame`.
#### 20180621
* 与非头部图标异常 修复
* 完善调查表单模块功能
* 参与摩尔吧改版总结讨论会
***
#### 20180615
* 与非网微信二维码展示入口
    * 爱板商城：通过 `后台管理系统-全局设置-元数据-底部关注我们 进行修改
* 摩尔吧改版测试修复
* 摩尔吧年中活动移动端设置100%展示 `$("meta[name='viewport']").attr('content', '');`
#### 20180614
* ADI商业项目专题页面制作需求更改
* 与非网微信二维码展示入口
    * 爱板master分支搜索更改字段即可
    * 爱板经验频道需要到服务器更改config下的stat_code.php
* 电路城PC端微信去掉
    * 已更新为与非网二维码 
* 凌力尔特社区7月份banner制作 --- 添加着陆页
* 罗姆社区排版细节修改
* 摩尔吧改版测试修复上传文件浏览器兼容性Bug：#837、#838
#### 20180613
* [ADI商业项目专题](http://www.eeboard.com/adi-measurement/)页面制作
    * PC、移动端上线，线上需求更改 
    * 此次活动主要使用到了表单之间的关联判断：大类套小类、多选框套文本输入的等
#### 20180612
* ADI商业项目专题页面制作
    * 申请测试、移动端端制作 
#### 20180611
* 例会
* ADI商业项目专题页面制作

*** 
#### 20180608
* ADI商业项目专题页面制作
#### 20180607
* 工程师节TDK修改需求
* 直播活动模板优化需求
* 电路城PC端微信去掉
    * 经过了eehub的api：`<script src="http://www.eehub.cn/api/v1/js/qrcode?source=cirmallWeibo&title=<%= encodeURIComponent('电路城微博') %>&desc=<%= encodeURIComponent('有问题联系我们\\nQQ 群：575608632') %>"></script>`，在cndzz中的footer设置如上参数
    * eehub中在`H:\github\eehub\client\assets\qrcode`目录下新增对应图片即可
#### 20180606
* 主站通用头部优化（待定）
    * 将之前新增的样式由一行恢复成两行，并添加微信二维码版块
* 完善调查表单模块功能测试修复
#### 20180605
* 完善调查表单模块功能
    * 优化移动端样式，兼容移动端常用浏览器
    * 完善移动端调取输入法的问题
    * 修改 `eeboard_forum_leads_notification` 模板的新增内容的样式
* 社区技术需求1：各个社区添加百度站长统计代码
    * adi、stmcu、nxpic、rf、rohm、microchip
    * 无权限ledlight、analog、infineonic
    * openhw后台暂无添加脚本处
#### 20180604
* 例会
* 完善调查表单模块功能之调查表单移动端问题
    * 安卓：输入框如果处于屏幕下方，当弹出输入法时，会将整个页面顶上去，然后整个页面就会被截断，无法恢复，解决办法：重新改写外层div的position：
    ```
    var myForm = window.parent.document.getElementById('aq_outside_myform');
    $('body').on('touchstart', function(ev) {
      myForm.style.position = 'fixed';
      ev.stopPropagation(); 
    });
    ```
    * 但是这样之后，屏幕下方的输入框会被输入法遮挡，解决如下：
    ```
    $('input[type="text"], textarea').focus(function() {
      myForm.style.position = 'absolute';
    });
    ```
    
    * 结果：保证了表单的整体性，但是在切换状态时会出现定位不准的情形
***
#### 20180601
* OpenHW社区logo更改
    * 底部配置需要将对应的图片资源投放至线上，然后替换对应图片资源的链接即可
    * 针对openhw社区论坛，去掉了通用头部

* openhw社区新增竞赛页面需求更改
#### 20180531
* OpenHW社区logo更改
    * 头部直接修改图片资源即可
    * 底部通过后台配置，正在查看如何配置
* 表单地区选项修改
    * 需要添加在地区二三级城市选择前默认值为【请选择】
    * 修改js文件 `http://account.eefocus.com/asset/module-user/common/eefocus-linkage.min.js`
    * 路径 `H:\github\deploy\usr\custom\module\user\asset\common\eefocus-linkage.min.js`
    * 在二级三级获取数据时多加一个参数(true)即可 `while (f < d) { c.render(f++, true}`
    * 问题：点击提交，未对二三级的值是否为【请选择】，作出判断

#### 20180530
* [与非网工程师节活动](http://www.eefocus.com/activity/engineerday2018)制作
    * 移动端测试修复，PC、移动端已上线 
#### 20180529
* 与非网工程师节活动制作
    * 移动端制作
    * 测试修改
#### 20180528
* 例会
* 与非网工程师节活动制作
    * 数据交互，功能完善，申请测试
***
#### 20180525
* 与非网工程师节活动制作
#### 20180524
* 更改LPC大赛的首页“项目提交”对应链接
* NXP社区blog页面添加new字样
* 与非网工程师节活动制作
#### 20180523
* 爱板及爱板旗下网站添加工商网监标识
    * 除了经验频道是jingyan.eebaord.com的域名，其他是www.eeboard.com的都已经添加 
* 与非网工程师节活动制作
* 参加与非网工程师节需求评审会议
#### 20180522
* 例会
* openhw社区新增竞赛页面需求更改
* 与非网工程师节活动制作
#### 20180521
* 网站备案切换工作之信息提示修改、备案信息修改
    * 关闭eeboard、cndzz、datasheet5的网站维护提示，并添加最新备案号
* openhw社区新增竞赛页面需求更改
* leads表单bug修复
    * 移动端，点击输入框，如果此输入框偏向浏览器的底部，输入法会自动顶上去，放置可视位置，但是此时会有一个问题：
        * 页面被截断，无法正常滑动至顶部，正在查找原因
***
#### 20180518
* 网站备案切换工作之信息提示修改、备案信息修改
    * 涉及到的网站有：eebaord、cirmall、moore8、datasheet5、nxpic、eehub、cndzz、(bom2buy)
#### 20180517
* 凌力尔特2018年6月份的banner添加着陆页
* leads表单bug修复
* 直播活动模板修改6.12活动链接
* 网站备案切换工作之信息提示修改、备案信息修改
#### 20180516
* openhw社区新增竞赛页面需求更新
* 网站备案切换工作之信息提示修改、备案信息修、制作503页面
#### 20180515
* 网站备案切换工作之信息提示、备案信息
* 恩智浦LPC双核挑战赛“项目投票”版块申请测试、已上线
#### 20180514
* 例会
* 参加关于主站工程师节的会议
* 恩智浦LPC双核挑战赛“项目投票”版块
***
#### 20180511
* 恩智浦LPC双核挑战赛“项目投票”版块
* 全站分享插件替换
    * 各个社区的文章详情页、英飞凌技术专题页【已上线】
    * 摩尔吧直播模板【已上线】
    * 爱板商城详情页【测试通过】
#### 20180510
* 电路城四周年庆线上修改
    * 增加奖品轮播
* openhw社区新增竞赛页面需求更改
    * 关于openhw社区打包发布时首页空白的问题，暂未解决
* 全站分享插件替换
#### 20180509
* [电路城四周年庆](http://www.cirmall.com/four-years)测试修改、已上线
    * 本次活动使用的功能点：刮刮卡功能（橡皮擦）、图片放大镜、娃娃机、缓冲锚点定位等
    
* openhw社区新增竞赛页面新增内容更替
* 分享插件替换之主站社区文章详情页、申请测试
    * 目前所有社区的文章详情页替换为：微信、QQ、QQ空间、新浪微博、更多等五类
#### 20180508
* 电路城周年庆活动制作、测试修改
#### 20180507
* 例会
* 电路城周年庆活动制作、数据对接、申请测试
***
#### 20180504
* 电路城周年庆活动制作
    * 功能等已完成，交付后台进行数据匹配等 
* 关于分享插件jiathis的暂停业务更换事项
    * 修改之前Wiki：[三个分享插件对比](https://github.com/eefocus/DevOps/wiki/%E4%B8%89%E4%B8%AA%E5%88%86%E4%BA%AB%E6%8F%92%E4%BB%B6%E5%AF%B9%E6%AF%94)
#### 20180503
* 例会
* 电路城周年庆活动制作
#### 20180502
* 电路城周年庆活动制作
***
#### 20180428
* TE医疗电子项目需求更改

#### 20180427
* 电路城周年庆活动制作

#### 20180426
* 体检
* [TE医疗电子项目单独表单页面](http://www.eeboard.com/te-medical-form/)制作【已上线】
* openhw社区新增竞赛页面需求更改
* 电路城周年庆活动制作
#### 20180425
* TE医疗电子项目制作
    * 新增[关于TE](http://www.eeboard.com/te-about/)页面 
* TE医疗电子项目单独表单页面制作
* 新社区-罗姆半导体社区需求更改

#### 20180424
* 电路城周年庆活动制作
* 电路城四周年活动技术讨论会
* TE医疗电子项目制作需求更改

#### 20180423
* 例会
* openhw社区新增竞赛页面需求更改
* 电路城周年庆活动制作启动

*** 
#### 20180420
* 参加电路城周年庆会议
* STM32中国峰会页面
    * 更改需求
* 直播活动模板优化需求更改
* [TE医疗电子项目](http://www.eeboard.com/te-medical/)制作
    * 测试修改、文档上传、已上线 
* [关于爱板活动制作的相关事宜归纳【持续更新】](https://github.com/eefocus/eeboard/wiki/%E5%85%B3%E4%BA%8E%E7%88%B1%E6%9D%BF%E6%B4%BB%E5%8A%A8%E5%88%B6%E4%BD%9C%E7%9A%84%E7%9B%B8%E5%85%B3%E4%BA%8B%E5%AE%9C%E5%BD%92%E7%BA%B3%E3%80%90%E6%8C%81%E7%BB%AD%E6%9B%B4%E6%96%B0%E3%80%91)

#### 20180419
* TE医疗电子项目制作
    * 申请测试
* NI项目EDM制作
#### 20180418
* 凌力尔特2018年5月份的banner添加着陆页
* 制作英飞凌生态圈的EDM
#### 20180417
* OpenHW社区页面制作修改
* TE医疗电子项目制作
    * 表单数据填充及各项判断、下载判断等
#### 20180416
* 例会
* TE医疗电子项目制作
    * 内容填充
***
#### 20180413
* 与非视频广告位功能需求更改
* TE医疗电子项目制作
    * 使用JSON数据结构，php循环渲染页面
#### 20180412
* TE医疗电子项目制作
* STM32中国峰会页面
    * 看直播增添多个链接需求 
#### 20180411
* OpenHW社区大赛页面制作
    * 申请测试、修改、上线 
#### 20180410
* STM32中国峰会页面需求更改
* OpenHW社区大赛页面制作
* 【记录】[针对单独的表单微调的解决办法，记在 这个最下面了，等过一段时间再总结一下，再改模板](https://github.com/eefocus/deploy/wiki/Leads%E8%A1%A8%E5%8D%95%E5%88%9B%E5%BB%BA%E6%B5%81%E7%A8%8B2)
#### 20180409
* STM32中国峰会页面需求更改
    * 主要更改直播时间段的几次状态切换，包括移动端 
* OpenHW社区大赛页面制作
#### 20180408
* 直播活动模板优化制作
    * PC需求更改、移动端制作、测试修改、上线
***
#### 20180404
* [直播活动模板优化制作](http://www.moore8.com/special/livevideo/)
    * 申请测试、上线 
#### 20180403
* [STM32中国峰会页面移动端制作](http://www.eefocus.com/activity/summit2018)
    * 申请测试、上线
* 直播活动模板优化制作
    * 需求有出入，确认之后，延长制作时间
#### 20180402
* 例会
* STM32中国峰会页面移动端制作
    * 移动端制作及需求更改 
***
#### 20180331
* STM32中国峰会页面制作【加班8h】
    * 新需求更新
    * PC端测试、上线
#### 20180330
* STM32中国峰会页面制作【申请测试】
    * 新需求更新
    * 测试过程中关于直播有比较大的争议，随后和相关负责人协商讨论了出了比较合理的方案 
#### 20180329
* STM32中国峰会页面制作【加班2h】
    * 制作直播页面
    * 需求改动比较大
    
#### 20180328
* STM32中国峰会页面制作
    * 制作粉丝狂欢节页面
    * 制作峰会日程页面
#### 20180327
* 参加电路城技术评审会议
* STM32中国峰会页面制作【加班2h】
    * 建立需要的文件、图片等静态资源
    * 制作粉丝狂欢节页面
#### 20180326
* 例会
* 设置LPC大赛的立即报名提醒活动已结束
* 树莓派4专题页面制作【移动端】
    * 申请测试、上线 
***
#### 20180323
* [树莓派4专题页面制作](http://www.eeboard.com/raspberry3bplus/)
    * 申请测试，测试修改，申请上线，打包发布
* 请假【3h】
#### 20180322
* 树莓派4专题页面制作
    * 加班【4h】
#### 20180321
* 例会
* 参加电路城改版会议
* 树莓派4专题页面制作
#### 20180320
* 主站通用头部优化【打包上线】
    * 整理本次优化[Wiki](https://github.com/eefocus/deploy/wiki/%E5%85%B3%E4%BA%8E%E4%B8%BB%E7%AB%99%E9%80%9A%E7%94%A8%E5%A4%B4%E9%83%A8%E4%BC%98%E5%8C%96) 
    * 修复搜索结果页底部页数被遮挡问题、包括移动端
    * 修复摩尔吧已完成页面头部遮挡问题
* 完善调查表单模块功能
    * 修复前端问题
#### 20180319
* 主站通用头部优化【测试修改、申请上线】
    * （记录）修改了`header.css`，已发布
    * 问题：1.提示点击未消除、account头部被占用
    * article已添加ios、信息提示消除等问题
    * primary 已改、已添加ios
    * search没有登录注册
***
#### 20180316
* 参加关于STM32中国峰会页面制作需求（PC+移动端）的会议
* 主站通用头部优化
    * 关于`new.eefocus.com`（指向`www.eefocus.com.article`）下的`bootstrap`相关插件的版本升级（升至v3.1.1)
    * 关于`eefocus_search`下的移动端样式修改
    * 关于`account`下的移动端样式修改
    * 目前，主站移动端有两套：一为之前做过的移动端模板，二为依据PC做的响应式
#### 20180315
* 主站通用头部优化
    * 整理记录[关于主站通用头部优化wiki](https://github.com/eefocus/deploy/wiki/%E5%85%B3%E4%BA%8E%E4%B8%BB%E7%AB%99%E9%80%9A%E7%94%A8%E5%A4%B4%E9%83%A8%E4%BC%98%E5%8C%96)
* 2018贸泽电子智·造创新峰会页面添加直播视频链接

#### 20180314
* 网站通用头部优化
    * 测试完毕，整理静态文件，嵌入到各个块里去
    * 问题：如何将本次修改一一放到各个模块里去
    * 想法：将图片资源投放七牛，将css制作成CDN，改动的文件缩减为主要的`..\top-bar.phtml`（头部）和`..\user-bar.phtml`（注册登录）
    * 解决：截止今天，卢朋正在创建CDN，所以将资源暂时投放至主站，后期建立成功，再进行投放
* openhw社区新增竞赛页面需求
    * 无设计稿，做一个页面，已上线
#### 20180313
* 网站通用头部优化
    * 测试修复，主要是浏览器兼容，还有一个信息提示高亮，初次加载无法显示，需要点击到个人信息，才会显示高亮
    * 将之前的移动端去掉硬来logo
#### 20180312
* 网站通用头部优化【申请测试】
* 例会
***
#### 20180310
* 网站通用头部优化
    * 根据设计稿重新制作头部排版
    * 登录注册模板更改
#### 20180309
* 网站通用头部优化
    * 根据设计稿重新制作头部排版
#### 20180308
* 网站通用头部优化
    * 查看主站头部通用代码，考虑从各个框架（主要是bootstrap.css）中解耦出来，单独弄一份静态文件，借鉴框架，做一份通用样式，然后在此基础做自定义设置
    * 然后考虑如果引用了框架，是否有影响，引用前如何，引用后如何，做了相关处理，无论引入框架顺序前后，保证不会有太大样式变动
    * 目前初步兼容了谷歌、火狐等浏览器，IE8等暂不做处理
    * 在本地单独做一份文件，待完成之后再嵌入至主站开发环境，做相关处理优化

#### 20180307
* 配合完善调查表单模块功能
    * 新增选项
* 2018贸泽电子需求更改、慕尼黑EDM修改
* 网站通用头部优化
    * 商讨如何更好地优化各个网站的通用头部
    * 经商讨，如果要全部网站统一更换，需要持续的时间较长，
现采取主要以主站头部优化为先，统一静态资源，整合头部内部结构，
经测试稳定之后，可结合具体的网站布局再进行各个兼容匹配
#### 20180306
* 参加刘雷关于[《Node异步流程控制实践总结分享会》](https://ray1121.gitbooks.io/node-flow-control/content/)
    * 了解Node相关的文档
* 慕尼黑上海电子展：看TE直播，享技术盛宴活动素材修改
    * EDM需求更改 
#### 20180305
* 例会
* 配合修改ST社区功能测试问题
***
#### 20180302
* 完善调查表单模块功能
    * 测试修改：新增模块的题型并不适用所有的模板，导致显示不一，目前只针对常用，并且需要用到的模板进行修改。
* ST社区PI后台功能修改
    * 测试修改：结合后台数据，添加需要判断的数据字段；
    * 解决：1.重复提交问题；2.删除时一项，再次选择无法选择的问题；
* 主站移动端广告投放显示不正确
    * 通过咨询晓诗投放移动端广告的过程，初步了解到：
    * 广告会通过设定的`width`和`heigh`传到服务器，即只接受相匹配的`width`和`height` ，否则，返回为空
    * 解决：不修改需要识别的`width`和`height`，在移动端添加`max-width：100%;max-height:45px`，即可。
#### 20180301
* 完善调查表单模块功能
* 协助晓诗查看投放H5广告冲突问题
    * 一个页面，如果投放两个类似的H5广告，会出现加载不正确的情况，但是删除任意一个，则另一个完全正常显示
    * 经过多次尝试，比如，更改事件监控、改写命名空间、变量名等，虽然运行正常，但其中一个依然无法加载完整
    * 晓诗给其中一个H5使用了iframe，但无法直接加外链，直接铺个遮罩层，解决。
#### 20180228
* Cirmall Edm改版制作【已完成】
* 完善调查表单模块功能查看问题原因
#### 20180227
* Cirmall Edm改版制作【申请测试】
* 帮忙安排制作凌力尔特2018年banner
    * 添加banner链接 
#### 20180226
* 2018贸泽电子智·造创新峰会EDM制作【申请测试】
* 例会

***
#### 20180224
* ST社区PI后台功能修改需求【已完成】
    * 在【分类】基础上新增【已选分类】，将之前唯一的分类划分为多个分类，并提交；
    * 在【分类】中点击要选择的分类，即可将具体内容显示在【已选分类】，在此项中，点击某一类，可删除；
    * 删除的某一项，如需再次添加，需点击【分类】中其他任一项，可再次点击，添加完成；
    * 同一项分类不再添加等； 
* 帮忙安排制作凌力尔特2018年banner
    * 添加banner链接 
#### 20180223
* 凌力尔特社区更换logo
    * edm更换logo 
* 2018贸泽电子智·造创新峰会页面需求更改
    * 字段修改、更新嘉宾信息
    * 取消登陆判断
* NXP社区首页开发板页面打开慢问题(已解决)
    * 修改nxp社区头部通用导航高度
    * 解决导航IE兼容问题
* ST社区PI后台功能修改需求
    * 功能初步制作 

#### 20180222【5h】
* 2018贸泽电子智·造创新峰会页面需求更改

***

#### 20180213【3h】
* 2018贸泽电子智·造创新峰会页面制作
    * 移动端修改【已上线】
* 2017贸泽电子智造创新大赛
    * 新增 2018贸泽电子 入口，将【立即报名】替换
* LPC大赛活动 需求更改banner

#### 20180212
* 2018贸泽电子智·造创新峰会页面制作
    * 需求更改【已上线】
    * 移动端制作【申请测试】
    
#### 20180211
* 2018贸泽电子智·造创新峰会页面制作
    * 需求更改【申请测试】 
***
#### 20180209
* 2018贸泽电子智·造创新峰会页面制作
#### 20180208
* 完善调查表单模块功能
    * 基本框架需要有增加、删除等功能，整理数据字段传至后台 
#### 20180207
* LPC大赛活动
    * 需求更改 
    * EDM制作【申请测试】 ，已交付
#### 20180206
* LPC大赛活动
    * 需求更改
    * 移动端测试完毕，已上线
    * EDM制作准备
* 半导体大赛英文版字段修改
#### 20180205
* [LPC大赛活动](http://www.nxpic.org/activity/LPCcontest)页面制作
    * PC端【已上线】
    * 移动端【申请测试】
* 例会
***
#### 20180202
* LPC大赛制作
    * 测试Bug修复，已提交再次申请测试，由于有TE项目优先上线，推迟至下周一
    * 使用的轮播图是以往经常使用的[插件bxSlider](http://www.bootcdn.cn/bxslider/)，此次需求需要自动滚动并且可左右切换，但是由于版本原因，点击导致自动轮播失效，并且左右晃动，于是切换至较低版本**v4.1.2**，并且修改了源码因为点击而取消自动轮播的事件判断，从而解决需求冲突
    * 移动端立即报名
#### 20180201
* LPC大赛制作
    * 测试Bug修改
    * 移动端首页【已完成】
#### 20180131
* LPC大赛需求更改【申请测试】
    * 主要是 **首页** 和 **立即报名** 
    * 立即报名功能简介：
    * 初始：登录，未登录
    * 未登录：提示登录，点击关闭跳转至登录页面；
    * 登录：如已填过信息，加载已填写信息；如未填写，初始化状态；
    * 表单是否填写、是否符合规则等错误信息提示；
    * 点击保存信息，是否正常反馈数据信息；
    * 点击修改信息，是否能正常修改并再次保存信息；
    * 上传图片是否正常；
    * 参赛信息和项目信息可单独提交
* 例会
#### 20180130
* TE页面首页制作
* LPC大赛需求更改

***
#### 20180127
* TE页面制作【加班】
    * 根据设计稿制作首页的等
#### 20180126
* LPC大赛制作
    * 制作立即报名，数据处理，样式整理
#### 20180125
* LPC大赛制作
    * 制作立即报名，填充详细内容，功能优化
    * 恩智浦社区通用头部尾部替换，替换为主站通用头部尾部，样式冲突调整
#### 20180124
* LPC大赛制作
    * 制作立即报名
* 写年终总结 
#### 20180123
* LPC大赛制作
    * 大赛首页已制作完成，主要是内容填充，以及几个滑动功能，及右侧悬浮框等功能制作
* 例会
#### 20180122
* LPC大赛制作
    * 由于放在NXP社区，之前的活动头部是NXP，这次活动头部需要拉取主站的头部，整理了一下
    * 制作大赛首页，切图等
***
#### 20180119
* TE页面制作
    * 制作资料下载页面 
#### 20180118
* TE页面制作
    * 放到主站活动下，将应用领域同步至活动下，并将通用部分内容与其它页面保持一致
    * 获取表格文本内容的模板
    * 应用领域需求更改
#### 20180117
* TE页面制作
    * 主要填充内容 

#### 20180116
* TE页面制作合并测试修改及内容填充
    * 修复了合并之后的一些通用样式的问题 
* 参加“2018贸泽电子智·造创新峰会页面”会议讨论
#### 20180115
* TE页面制作之应用领域
    * 功能完善，符合需求
    * 内容填充，量比较大
* 例会

***
#### 20180112
* TE页面制作之应用领域
#### 20180111
* 爱板论坛新页面设置调整
    * 1.头部通栏下，论坛版块添加各个类的链接；2.左侧版块导航，同上添加链接；3.【最新帖子】【最新热门】添加分类等。 
* 电路城添加网监标识，导致移动端部分页面遮挡修复
#### 20180110
* 2017贸泽电子智造创新大赛“项目投票”环节界面【申请上线】
* 爱板论坛新页面设置调整【申请测试】
    * 版块加单独链接，包括通栏导航、左边侧栏
    * 【最新帖子】【最新热门】添加分类
#### 20180109
* 2017贸泽电子智造创新大赛“项目投票”环节界面
    * 测试修改
* 例会
#### 20180108
* 2017贸泽电子智造创新大赛“项目投票”环节界面【申请测试】
    * 测试Bug修复

_2017贸泽电子智造创新大赛“项目投票”环节界面前、后台功能简介：_

* 前台：
    * 项目列表排序：默认->按照时间降序，再次点击为升序；切换票数类默认为降序，再次点击为升序
    * 点评：各个项目的具体论坛
    * 投票：1.一个项目同一用户只能投一次，再次点击被禁止；2.同一用户可投5个不同项目，并有相关提示；3.投票时间截止，弹出提示：可查看人气投票结果，包括点击投票按钮等
    * 页数：可点击，可输入

* 后台列表页：
    * 项目列表排序、页数等（同前台）
    * 加票：分为统一加票、单个项目加票（一次加5，次数不限）
    * 编辑：跳转至项目编辑页面
    * 发布：如未发布，高亮显示，点击可发布，之后不可点击；如已发布，可点击编辑再次保存或发布

* 后台项目编辑页：
    *  项目名称：可更改，如为空，提示为空
    *  项目团队名称：不可更改
    *  图片：点击可从弹出框中选择图片，点击选中Icon即可
    *  保存&发布：保存->可在列表页发布；发布：列表页已发布，不可点击；如保存&发布成功，提示3s之后返回列表页，或点击链接，即可返回列表页
***
#### 20180105
* 2017贸泽电子智造创新大赛“项目投票”环节界面
    * 后台API获取处理
    * 功能完善，符合预期需求
#### 20180104
* 2017贸泽电子智造创新大赛“项目投票”环节界面
    * 后台项目列表页面功能完善，接口处理
    * 后台项目编辑页面：`http://www.eefocus.com/activity/mouser2017_contest/adminLeads`
    * 后台项目编辑功能完善，接口处理
#### 20180103
* 2017贸泽电子智造创新大赛“项目投票”环节界面
    * 投票页面功能完善，移动端处理
    * 后台项目列表页面：`http://www.eefocus.com/activity/mouser2017_contest/admin`
* 例会
#### 20180102
* 2017贸泽电子智造创新大赛“项目投票”环节界面
    * 投票页面制作 
* 刘雷讲解关于电路城改版所用到的技术[WIKI](https://github.com/eefocus/cndzz/wiki)
* 与非网《全民嗨评》专题的评论显示需求更改
    * 将按点赞数排布顺序改为按评论时间来排序，最新评论显示在第一页 

***
***
***
#### 2017/12/29
* nxp添加开发板列表页【已上线】
* 整体头部调整【申请测试】【已上线】
    * sso单独调取文件`\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\themes\passport\default\includes\entrance.php` 
* 电路城底部添加工商网监，导致部分底部被遮挡【已修复】
    * 在原有基础上，增高`html`的总高度

#### 2017/12/28
* nxp添加开发板列表页【申请测试】
* 整体头部调整
    * 所有网站头部去掉移动客户端，除硬来
    * 不更改原有的功能模块，只是修改css文件，以及调取css文件的版本号
    * 【移动端客户端】调取来自 `http://www.eehub.cn/`，测试环境为：`192.168.0.17 qa.eehub.cn`，url：`http://qa.eehub.cn:3000/`
#### 2017/12/27
* nxp添加开发板列表页
    * 样式制作完毕，和刘卓配合，获取数据，写入模板 
* win10 重新安装docker
    * 打开docker报错，然后升级出错，直接重新安装 
    * 使用管理员身份运行`CMD`，跳转至目标目录`../src`下执行`init-local-env.bat`
    * 执行代码部署脚本
    * 构建镜像 `docker-compose build --no-cache`
    * 激活Nginx配置文件 `site-enable.bat all`
    * 启动容器 `docker-compose up -d`

| A | B |
--- | ---
`sso-eefocus-com\deploy-local.bat` | `account-eefocus-com\deploy-local.bat` 
`www-eeboard-com\deploy-local-wordpress.bat` | 
#### 2017/12/26
* 与非网文章系统PC端需求更改
    * 标签高亮、正文字体增大等
* 配合晓诗，查看广告点击关闭失效的原因
    * 原因：在页面未加载完毕之前，点击关闭按钮有效；加载完毕之后，由于触发了`onload`函数，此函数给每一个`a`标签绑定了`onclick`事件，所以导致多个绑定事件被覆盖，无法关闭 
    * 解决：将之前的**关闭函数**放入在`href`里，即可避免这种冲突
#### 2017/12/25
* 例会
* ecbcamp网站添加备案信息需求更改
***
#### 2017/12/22
* 与非网专题Dreamweaver模板制作【申请测试】
    * 测试修改
    * 已提交给运营
* cirmall、摩尔吧添加工商网监标识
    * 摩尔吧线上已更新，cirmall由于活动占用，暂时已提交代码，后续活动上线会一起打包上线 
    * cirmall测试完毕
#### 2017/12/21
* 与非网专题Dreamweaver模板制作
    * 数据调节，后台配置调节 
    * 1.起初模板建立在活动页面下，后台数据交互成功之后，需要迁移到后台活动页面创建，会出现一些问题，比如登录等情况，后续配合刘卓做了修复；
    * 2.之前模板内容比较乱，做了统一整理，并将新增评论这一块单独写在一起，方便后续单独使用；
* 开会学习分享
#### 2017/12/20
* 与非网专题Dreamweaver模板制作 
    * 根据设计稿统一样式 
    * 获取接口调节数据

* 主站移动端登录需求更改【已上线】
    * 由于将css单独拎出来出现了些问题，尤其是导航条部分，二级菜单在安卓机上会出现多余滚动条，已修复。
    * 测试环境获取私信条目已修复
* NXP首页右侧投放广告
    * 由于更新了社区测试环境，暂且没有更新
#### 2017/12/19
* 主站移动端登录需求更改
    * 问题：手机端获取不到私信的信息，接口直接访问 `account.eefocus.com`,需要后台调节 
    * 已获取新接口，需要再次测试确认是否有错
* 与非网专题Dreamweaver模板制作 
* 整理Wiki[关于主站移动端改版](https://github.com/eefocus/deploy/wiki/%E5%85%B3%E4%BA%8E%E4%B8%BB%E7%AB%99%E7%A7%BB%E5%8A%A8%E7%AB%AF%E6%94%B9%E7%89%88)
#### 2017/12/18
* 例会
* 主站移动端登录需求更改【申请测试】
    * 头像全部放在圆形白边框里，调取于用户头像
    * 如有收到私信，则头像右上角小圆点高亮，并且在下拉菜单中的私信里显示具体条目，并高亮，默认不显示
    * 若超过 99 条私信，显示 99+
***
#### 2017/12/15
* NXP开发板资料页面制作【申请上线】
    * 测试完毕，申请上线，需要刘卓导入数据，再查看差异性，进行修复
    * NXP需求需运营确认：是在nxp社区首页头部右侧添加banner还是广告位？
* 硬禾实战营FPGA页面修改【申请上线】
    * 测试完毕，已上线，已确认 
#### 2017/12/14
* NXP开发板资料页面制作
    * 测试bug修复，主要保持与设计稿保持一致，各个浏览器兼容 
* 硬禾实战营FPGA页面修改
    * 主要集中在课程导师轮播图重写 
  
#### 2017/12/13
* NXP开发板资料页面制作【申请测试】
    * 测试修改 
#### 2017/12/12
* 例会
* NXP开发板资料页面制作
    * 完成了三个社区（nxp\st\microship）的各个页面
    * 需要将各个内容分割成单独的块区，添加至模板里去
    * nxp layout: `\\192.168.0.21\public\sns.eefocus.com\release\usr\theme\freescale\template\layout-demoboard.phtml`
#### 2017/12/11
* NXP开发板资料页面制作
* ecbcamp网站添加备案信息
    * 只添加了icp备案，公安备案暂缺 
***
#### 2017/12/8
* 与非网年终活动页面移动端制作【申请测试】【申请上线】
    * 修复移动端之间兼容问题
* 与非网年终活动页面制作需求更改
* [与非网主站移动端改版总结](https://github.com/eefocus/deploy/issues/1608)
#### 2017/12/7
* 与非网年终活动页面制作【申请上线】
    * 测试Bug修复，并上线
    * 后台页面删除恢复等功能优化，之前有判断失误等问题
    * 增加评论完成之后，如成功则在不刷新页面的情况下跳转至评论信息，按照时间排布顺序，即跳转至最后一页
* 与非网年终活动页面移动端制作
    * 制作PC端布局时加入了移动端布局，细节处理
#### 2017/12/6
* 与非网年终活动页面制作【申请测试】
    * 1.投票联动高亮是否正确显示
    * 2.投票功能是否正常使用，每个ID投票一次，可多选
    * 3.评论是否正常
    * 4.获取评论列表是否正常
    * 5.点赞是否正确反馈
    * 6.结果页饼图高亮是否正常显示等
* 与非网年终活动页面后台制作
#### 2017/12/5
* 与非网年终活动页面制作【PC完成80%】
    * 投票功能完善、获取评论列表渲染
    * 点赞、页数跳转等功能优化
    * 获取后台数据并使其正确反馈，并以弹窗等形式呈现
    * 饼图数据获取，需待进一步完善
* 请假【1h】
* 加班【2h】(19:00-21:00)
* 例会
#### 2017/12/4
* 与非网年终活动页面制作
    * 投票联动功能完善，取值判断
    * 评论点赞布局，功能制作，获取接口
    * 饼状图功能制作
***
#### 2017/12/1
* 与非网主站移动端改版线上bug修复
    * 文章中的设计技巧里获取数据判断出错，无法进一步加载页面，已逐个修复
    * 主站问题修复
* 泰克视频库需求更改
    * 主要添加核心篇、案例篇等内容
* ecbc添加备案
#### 2017/11/30
* 与非网年终活动页面制作【30%】
* 与非网主站移动端改版【申请上线】
    * 修复主要问题：数据调取缓慢，会有相关问题报错，滑动至底部无法加载新数据等 
#### 2017/11/29
* 与非网主站移动端改版测试修改
* 泰克有奖问答抽奖活动更换
#### 2017/11/28
* 例会
* 泰克有奖问答抽奖活动更换
* 与非网主站移动端改版
    * 对于个人登录新增了登录之后出现二级菜单
    * 一些问题修复优化
#### 2017/11/27
* 泰克更换专家大讲堂tag
* 与非网主站移动端改版【bug修复】
***
#### 2017/11/24
* 与非网主站移动端改版【bug修复】
    * 主要修复了git上所提issues
    * Tag页 `\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\module\article\template\front\list-mindex.phtml`
    * 设计技巧二级菜单 `\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\module\channel\template\front\index-mlist.phtml`
#### 2017/11/23
* 与非网主站移动端改版【申请测试】
    * 修复移动端间差异性、与设计稿不符等bug
    * 测试发现一些未知bug，原因在于某些模板没有调取新的样式及功能
    * 部分链接跳转不能正常跳转，可能与测试环境有关等
    * 主要：头部导航栏高亮判断以及定位居中，会出现一些未知错误，需要逐个判断是否为当前页，是否处于二级菜单，是否已出发事件完毕等
#### 2017/11/22
* 与非网主站移动端改版
    * 在线课程：三种类型判断，顺序倒序判断，数据转义 
    * 技术讨论：跨头部判断获取数据
    * 通用头部通过url判断当前页面，导航条定位滑动并高亮
    * 新增版块：
    * 电路方案 `http://www.eefocus.com/activity/m/circuitry`
    * 开发板评测 `http://www.eefocus.com/activity/m/evaluation`
    * 技术讨论 `http://www.eefocus.com/activity/m/community`
    * 在线课程 `http://www.eefocus.com/activity/m/course`
#### 2017/11/21
* 与非网主站移动端改版
    * 开发板评测【90%】
    * 电路方案【90%】
    * 在线课程【50%】
    * 技术讨论【60%】
#### 2017/11/20
* 与非网主站移动端改版【5h】
    * 开发板评测【50%】
    * 电路方案【50%】
    * 更改移动端页面滑动加载js
* 爱板经验频道字段添加
    * 每月之星增加公告提示 
* 例会
***
#### 2017/11/19
* 与非网主站移动端改版【加班】(4h)
    * 活动页【90%】
    * 整合静态资源，主站+文章，样式统一整理
    * 活动 `\\192.168.0.31\vhosts\www.eefocus.com\release\usr\custom\module\activity\template\front\ma-index.phtml`
#### 2017/11/18【加班】(8h)
* 与非网主站移动端改版
    * 资讯文章详情页 【70%】
        * 主要重新布局文章页底部详情内容，多种情况判断，如：页数、作者简介、与非网二维码、全部评论、继续阅读、相关推荐等
    * 资讯模板 `\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\theme\channel\template\layout-mobile.phtml`
    * 全部评论 `\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\module\comment\template\front\comment-lead.phtml`
#### 2017/11/17
* 与非网主站移动端改版
    * 博客列表页【90%】
    * 博客详情页【90%】
    * 资讯首页列表页【70%】
    * 资讯文章详情页【10%】
    * 资讯：`\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\module\article\template\front\list-mindex.phtml`
    * 资讯详情：`\\192.168.0.31\vhosts\www.eefocus.com.article\release\usr\module\channel\template\front\index-mdetail.phtml`
    * 文章页开发环境配置hosts：`192.168.0.31 engine.eefocus.com`，URL：`http://engine.eefocus.com/article`
#### 2017/11/16
* 与非网主站移动端改版
    * 通用头部细化【90%】
    * 博客详情页
    * 原创页面结构重构，原始模板数据需要重新排版
    * 原创： `\\192.168.0.31\vhosts\www.eefocus.com\release\usr\custom\module\activity\template\front\m-index.phtml`
    * 博主页面： `\\192.168.0.31\vhosts\www.eefocus.com\release\usr\module\blog\template\mobile\homepage-list.phtml`
#### 2017/11/15
* 主站登录注册上线，线上问题查看修复【2h】
* 与非网主站移动端改版【6h】
    * 主要集中在通用头部细化【80%】
    * 博客页【90%】
    * 移动端模板：`\\192.168.0.31\vhosts\www.eefocus.com\release\usr\theme\eefocus\template\layout-mobile.phtml`
#### 2017/11/14
* 与非网主站移动端改版【3h】
    * 关于移动端头部能否通用，细节优化，目前主要将博客的移动端头部建立单独文件
* 例会
* 开会
    * 关于电路城移动端改版，刘雷综合演讲关于此次改版的技术引用细节
#### 2017/11/13
* 与非网主站移动端改版【8h】
    * 博客主页 `\\192.168.0.21\public\www.eefocus.com\release\usr\module\blog\template\mobile\index-index.phtml` 
    * 主要完善了头部移动端样式 + 导航
***
#### 2017/11/12
* **Summary about login register template** 
```php
// About the login template

// 初始登录模板：
\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\themes\passport\core\loginuserpass.php
// 功能模板：
\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\templates\..
// 静态资源：
\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\www\resources\..

// About the register template

/*
* 后台发布：192.168.0.31 account.eefocus.com/admin
* 所有的文件优先使用 ..\usr\custom\module\user\template\..路径，然后使用 ..\usr\module\user\template\..路径
* 语言文件 ..\usr\custom\user\locale\zh-cn\default.po 编译之后需要和此目录下的 default.mo 同时上传至Git仓库 
*/

// 注册模板 
\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\register-index.phtml
// 密码找回
\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\password-find.phtml
// 重置密码
\\192.168.0.31\vhosts\account.eefocus.com\release\usr\module\user\template\front\password-success.phtml
// 激活邮件
\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\register-resend-activation-success.phtml
// 中英文语言文件
\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\user\locale\zh-cn\default.po

// 第三方登录绑定模板：
\\192.168.0.31\vhosts\sso.eefocus.com\release\modules\eefocus\templates\bind.php
// 第三方登录配置文件：
\\192.168.0.31\vhosts\sso.eefocus.com\release\modules\eefocus\www\bind.php
```
#### 2017/11/10
* 登录注册Bug测试修复【8h】
    * 修复 `#1483 #1528 #1527 #1529` 等bug
    * 第三方登录绑定模板： `\\192.168.0.31\vhosts\sso.eefocus.com\release\modules\eefocus\templates\bind.php`
    * 第三方登录配置文件： `\\192.168.0.31\vhosts\sso.eefocus.com\release\modules\eefocus\www\bind.php`
#### 2017/11/09
* 登录注册Bug修复，及申请测试【8h】
    * 关于移动端与设计稿不符等Bug 
    * 关于猎豹、360、IE等兼容模式浏览器的Bug `#1490 #1521 #1521`
    * 关于**中英文字体**互换的问题：（优先使用`custom`目录下的文件）
    * 优先使用此目录下的文件： `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\locale\zh-cn\default.po`
    * 接着再使用此目录： `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\module\user\locale\zh-cn\default.po`
#### 2017/11/08
* 登录注册Bug修复【8h】

    * 修复 `#1465 #1469 #1479 #1483 #1505 #1507 #1512 #1519 #1520 #1522 #1523 #1526`等BUG

    * 密码找回 `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\password-find.phtml`
    * 激活邮件 `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\register-resend-activation-success.phtml`
#### 2017/11/07
* 登录注册Bug修复【2h】
    * 修复修改密码成功之后反馈信息，中英文文件更改
    * 修复了注册单击提交按钮时无法提交或直接提交的Bug
    * 重置密码： `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\module\user\template\front\password-success.phtml`
    * 中英文互换文件 `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\module\user\locale\zh-cn\default.mo`

* 开会---关于电路城移动端改版
* 例会
#### 2017/11/06
* 登录注册Bug修复【4h】
    * 后台 `192.168.0.31 account.eefocus.com/admin`
    * 注册模板  `\\192.168.0.31\vhosts\account.eefocus.com\release\usr\custom\module\user\template\front\register-index.phtml`
    * 修复IE10、360等输入框默认提示，如关闭，密码查看等
    * 修复输入栏Focus时样式变化
    * 修复服务条款#1483
    * 修改判断是否选择功能
***
#### 2017/11/3
* 了解用户登录注册功能
* win10上使用Docker失败，无法正常使用开发环境，运维卢朋和晓诗正在排查
    * `218.4.165.170`只是公用网络的IP，按理论来说，应该是`127.0.0.1`
#### 2017/11/2
* 登录 `//sso.eefocus.com/module.php/core/loginuserpass.php?`+`字段`
    * 初始登录模板：`\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\themes\passport\core\loginuserpass.php`
    * 功能模板：`\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\templates\..`
    * 静态资源：`\\192.168.0.21\public\sso.eefocus.com\release\modules\eefocus\www\resources\..`
    * 忘记密码：
        * 邮箱找回`http://account.eefocus.com/user/password/find/`
        * 手机找回`http://account.eefocus.com/user/password/mreset/`
* 注册 `//account.eefocus.com/user/register`

#### 2017/11/1
* 例会
* 启动win10内置linux子系统
    * 如何从Ubuntu中切入到Windows中对应的盘符：
    * `通过"/mnt/【盘符】/目录"的方式访问Windows目录`
    * `通过win+R，输入bash，直接进入`
#### 2017/10/31
* win7安装docker，启动 `boot2docker.iso`总是失败，将此iso放置对应的 `cache`区，启动 `start.sh`,也无法识别，会报 `out-of-data`，然后开始从`github.com`下载，一段时间后，报错。
* win8安装docker，成功，正在测试是否能启动测试环境
* 将win7升级win10，安装docker，会发生意外报错，正在尝试重新安装
* 总结：
    * 一定要开启CPU虚拟化，如果没有，在BISO界面开启，如：`Configuratio > Intel Virtual Technology > Enabled`
    * 在docker安装成功之后，要在 `Settings` 里的 `Shared Drives`开启对应盘符，然后 `Apply`
    * 启动开发环境的配置，一定要先开启全局配置文件，然后再找到各个对应的位置，开启相对应的配置文件

#### 2017/10/30
* 半导体大赛中文版需求更改
* 安装[Cmder](http://cmder.net/)，推荐mini版本
* 启动docker本地开发环境，测试成功
* Hosts:
```
#Docker Start
218.4.165.170 sso.eefocus.com account.eefocus.com www.eeboard.com jingyan.eeboard.com asset.semidata.info static.semidata.info upload.semidata.info
#Docker End
```
* win10 Docker在运行过程中内存占比较大，可在`settings-advanced`更改 `Memory`的大小，我设置了最小值 1024MB
* win7安装Docker[完整记录在 windows7 下使用 docker 的过程](http://www.jianshu.com/p/d809971b1fc1)

***
#### 2017/10/27
* 根据文档启动docker,并尝试启动与非网本地开发环境
    * [基于Docker构建与非网开发环境](https://github.com/eefocus/DevOps/tree/dev-env-based-on-docker)
* 配置本地路径参数 `.env`，如下：
```php
EEF_LOCAL_REPOS_BASE_DIR=Z:/docker/eefocus
EEF_PROJECT_BASE_DIR=Z:/docker/eefocus-share/opt/vhosts
EEF_DATA_BASE_DIR=Z:/docker/eefocus-share/data/vhosts
EEF_LOG_BASE_DIR=Z:/docker/eefocus-share/data/log
EEF_DEPLOY_BASE_DIR=Z:/docker/eefocus/DevOps/src
EEF_ENV=aio-development
```
* 打开管理员Windows PowerShell
    * `COPY /Y .env-aio-sample .env`
* Compose配置文件 `docker-compose.yml`  ，一般不需要配置
    * `MKLINK docker-compose.yml docker-compose-aio.yml`

* 脚本初始化，切换到文件路径对应位置： `init-local-env.bat`
* 执行部署脚本，从而创建脚本设置文件等：
    * `sso-eefocus-com\deploy-local.bat`
    * `www-eeboard-com\deploy-local-wordpress.bat`
* 镜像构建：`docker-compose build --no-cache`
* 启动：`docker-compose up -d`，如：
    * `PS Z:\docker\eefocus\DevOps\src> docker-compose up -d`

* 几次尝试，会发生一些错误

#### 2017/10/26
* 启动Hyper-V,报错：**更新出现错误代码0X80070057**
* 尝试安装Docker失败之后，更新升级win10，有一条累计更新总是更新失败，之后使用官方 [更新工具](https://www.microsoft.com/zh-cn/software-download//windows10)，一路重新升级安装最新版win10
* 更新完成，重新启动 Hyper-V，启动成功
* 安装Docker，等待之后会弹出一个界面，安装成功，打开管理员：Windows PowerShell
* 输入： 
    * docker image
    * docker info
    * docker version
* 右击Dcoker图标，打开Settings-Shared Drives，选择相对应的盘符，开启对应盘符的权限


* 右击Dcoker图标，打开Settings-Daemon，添加[阿里云镜像加速器](https://github.com/yeasy/docker_practice/blob/master/install/mirror.md)，这样速度会快好多
    * docker run ubuntu
    * docker run -it --rm ubuntu bash
    * exit
* [github上的《Docker — 从入门到实践》](https://github.com/yeasy/docker_practice/blob/master/SUMMARY.md)
* 使用另一台台式电脑，从win7升级win10，安装完成之后显示专业版，但在激活之后显示成了教育版，虽然Hyper-V能够启动，Docker安装却不成功
#### 2017/10/25
* javascript算法练习总结[JavaScript算法初级练习](http://www.imooc.com/article/20814)
* 初次尝试在win10安装Docker
    * **win10要求：** 1.企业版、专业版、教育版；2. 64位；3.最小4G内存；4. CPU 支持 VM 监视器模式扩展（Intel CPU 上的 VT-c）。
    * [下载地址](https://docs.docker.com/docker-for-windows/install/#about-windows-containers-and-windows-server-2016)
    * **win10安装docker出现问题：**
    * 打开docker,提示没有启动hyper-V
    * 启动hyper-V告知参数错误
    * 启动修复功能，修复失败
    * 卸载docker,重启，再次尝试，失败
    * 更新win10系统，再次尝试，失败
#### 2017/10/24
* javascript简易算法练习
* 听老大讲解Docker
* 半导体中文版需求更改

#### 2017/10/23
* 例会
* [GreenSock (TweenMax) 极简入门指南](https://segmentfault.com/a/1190000007496078)
* 广告投放试行
***
#### 2017/10/20
* 罗姆视频页面模板制作【已上线】

#### 2017/10/19
* 罗姆视频页面模板制作【已申请测试】
    * 无登录视频播放模板：`leture_video.php`，移动端播放适配

#### 2017/10/18
* 罗姆视频页面模板制作
    * 新增无登录状态模板：`course_view_nologin.php`，删除与登录注册相关的判断

| L | R |
| --- | --- |
|**课程类别**模板路径| `Z:\wamp\www\oe\source\moore8\views\course_view.php`|
|**直播课程**模板路径| `Z:\wamp\www\oe\source\moore8\views\course_view_trainning.php`|
|**课程播放**模板路径| `Z:\wamp\www\oe\source\moore8\views\course_index.php`|
|本地开发hosts | `127.0.0.1 www.moore8.com`|
|部署moore8详情| [戳我试试](http://192.168.0.8:8080/doku.php?id=%E7%BD%91%E7%AB%99:moore8:%E6%91%A9%E5%B0%94%E5%90%A7%E9%83%A8%E7%BD%B2)|
|测试视频| http://www.moore8.com/courses/1108|
#### 2017/10/17
* 半导体长三角区时间更改
* 半导体大赛中文版需求更改
    * 1.截止目前，累计评委 44 位；
    * 2.合作单位LOGO合计 53 家；
    * 3.首页Banner已有链接已加（常州、成都）；
    * 4.首页特色服务新加 赛思库；
* 例会

#### 2017/10/16
* 高峰论坛时间更改
* [JS BOM对象操作](http://techbrood.com/h5b2a?p=js-bom)快速查找
* [JS DOM对象操作](http://techbrood.com/h5b2a?p=js-dom)快速查找
* [JS Ajax](http://techbrood.com/h5b2a?p=js-ajax)快速查看
* [ES6新引入的语法特性](http://techbrood.com/h5b2a?p=es6-features)
* [前端开发教程汇集](http://caibaojian.com/book/)
* 前端网发布笔记[HTML5 Canvas 图形绘制 初级](http://www.qdfuns.com/notes/32286/453691c72f71e7534b062c8baa8e3506.html)
***
#### 2017/10/13
* 泰克 _线下研讨会_ 更换奖品图片
* 关于 `particles.js`配置JSON的练习笔记：[HTML5 Particles.js移动节点粒子链](http://www.qdfuns.com/notes/32286/c05adac0d8a4f65121707a336bd1190b.html)
* 关于*高峰论坛移动端* 的总结：
    * 在PC浏览器模拟移动端的实际效果在IPhone中几乎差不多，但是在安卓中，浏览器之间有一些不同之处：
    * 安卓主流浏览器应该是UC浏览器，QQ浏览器等，360浏览器等，由于在底部有默认的设置等一栏，会大大缩减视口的高度，这对于设置了 `vh`等自适应视口的元素，会有所不一致，反观谷歌浏览器、火狐浏览器底部为空，和PC模拟移动端基本保持一致

#### 2017/10/12
* 高峰论坛移动端测试修改【已上线】
* 2017mouser大赛 _立即报名_ 需求更改
* 半导体中文版需求更改
    * 目前四点新需求中，涉及到的图片比较多，需要图片统一设计，【待定】

#### 2017/10/11
* 高峰论坛PC端制作测试修改【已上线】
    * [高峰论坛](http://www.eefocus.com/activity/semiconductor/forum)
    * IE浏览器中的 `table` 一行渐变只能加在 `<td></td>`上，所以使用了折中的办法，即每一个td取中间值，然后合并零界点，就可以组成一行渐变色。
    * [IE10、IE11对于表单一行渐变色的处理](http://www.qdfuns.com/notes/32286/b003123bf504558336779a1f00b7082a.html)

* 高峰论坛移动端【申请测试】
    * 调节了与之前项目的导航融合
    * 使用了`vw, vh`等单位，比如：banner上的自适应动画，基本是根据视口大小自动获取高度
    * 使用了矢量图 `svg`等

* 万人FPGA大赛右侧分享qq群二维码更换
#### 2017/10/10
* 高峰论坛PC端制作【申请测试】
    * banner特效增加，使用了 `particles.js` ,[particles.js中文开发手册](http://www.cnblogs.com/zx-admin/p/7030978.html)
    * `<script src="https://cdn.bootcss.com/particles.js/2.0.0/particles.min.js"></script>`
    * 实例：[HTML5 Particles.js移动节点粒子链](http://wow.techbrood.com/fiddle/36662)
    
* 关于微信分享，缩略图无法显示，[微信6.5.6更新后H5分享出去没有图片](https://segmentfault.com/q/1010000008866353/a-1020000009250851)
    * 微信6.5.6版本以后，修改了分享规则：分享的连接必须在公众号后台设定的js安全域名内！
* 关于第三方分享 `jiathis` 网站奔溃，导致我们网站分享功能失效，我这边重新使用了[百度分享](http://share.baidu.com/code/advance)，赵蜜那边使用了 [bShare](http://www.bshare.cn/)，基本上两者区别不大，配置方面感觉百度分享稍微直观一些
    * 两个一起使用，后期可根据网站特点以及需求，酌情选择使用某一个
```
window._bd_share_config = {
	common : {
		bdText : '自定义分享内容',	
		bdDesc : '自定义分享摘要',	
		bdUrl : '自定义分享url地址', 	
		bdPic : '自定义分享图片'
	},
	share : [{
		"bdSize" : 16
	}],
	slide : [{	   
		bdImg : 0,
		bdPos : "right",
		bdTop : 100
	}],
	image : [{
		viewType : 'list',
		viewPos : 'top',
		viewColor : 'black',
		viewSize : '16',
		viewList : ['qzone','tsina','huaban','tqq','renren']
	}],
	selectShare : [{
		"bdselectMiniList" : ['qzone','tqq','kaixin001','bdxc','tqf']
	}]
}
```
* 例会
#### 2017/10/09
* 高峰论坛PC端制作【70%】
    * 主要完成了布局，内容填充，百度地图填充
***
#### 2017/09/30
* 泰克新示波器之下研讨会【已上线】
    * [百度地图API](http://api.map.baidu.com/lbsapi/creatmap/)，设置定位小图标的时候或许会出错（无法正常显示），直接在 js 函数 `createIcon(json) `替换掉图片的链接即可（前提是已设置相关icon）

* 2017Mouser大赛之首页新增大赛评委

#### 2017/09/29
* 泰克新示波器[线下研讨会](http://www.eefocus.com/activity/Tektronix/seminar)制作【已申请测试】
    * 页面制作，报名表单、百度地图
    * 优化了头部导航，可定位在头部；优化了banner高度等

#### 2017/09/28
* 泰克新示波器【线下研讨会】准备制作
    * 由于之前安装的PS、CC等打开设计稿直接报告无反应，强制关闭，遂在设计师的推荐下，安装最新款2017CC，删除之前所有的PS旧版本，也清除了相关注册表
    * 优点：针对 window10 速度快，顺滑，功能强大，界面简洁，舒服；重点：速度快
    * 缺点：强大功能的背后，就是性能的消耗；打开一个 130M 大小的设计稿，内存消耗竟可高达 1700M，对于8G内存，着实有些吃不消
    * 总结：在不考虑内存的情况下，强烈推荐
* HTML5 `canvas` 属性了解：
    * [event.clientX](http://www.w3school.com.cn/jsref/event_clientx.asp) 事件属性返回当事件被触发时鼠标指针向对于浏览器页面（或客户区）的水平坐标
    * [event.clientY](http://www.w3school.com.cn/jsref/event_clienty.asp) 事件属性返回当事件被触发时鼠标指针向对于浏览器页面（客户区）的垂直坐标
    * [fillStyle](http://www.runoob.com/jsref/prop-canvas-fillstyle.html) 属性设置或返回用于填充绘画的颜色、渐变或模式
    * [fillRect()](http://www.w3school.com.cn/tags/canvas_fillrect.asp) 方法绘制“已填色”的矩形。默认的填充颜色是黑色
    * [clearRect()](http://www.w3school.com.cn/tags/canvas_clearrect.asp) 方法清空给定矩形内的指定像素
    * [strokeStyle](http://www.runoob.com/tags/canvas-strokestyle.html) 属性设置或返回用于笔触的颜色、渐变或模式
    * [sqrt()](http://www.w3school.com.cn/jsref/jsref_sqrt.asp) 方法可返回一个数的平方根。 
    * [atan()](http://www.runoob.com/jsref/jsref-atan2.html) 方法可返回数字的反正切值
* [HTML5 Particles.js移动节点粒子链](http://wow.techbrood.com/fiddle/36662)
* [HTML5 Canvas粉尘态粒子引力效应动画特效](http://wow.techbrood.com/fiddle/36659)

#### 2017/09/27
* 泰克新示波器的申请试用字段添加
* 学习使用HTML5 [Canvas](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API/Tutorial)
    * 学习[HTML5跟随鼠标移动的雪花动画](http://wow.techbrood.com/fiddle/31775)
#### 2017/09/26

* [万人FPGA大赛抽奖](http://www.eeboard.com/fpga-lottery/) 页面【已上线】
    * 由于使用了 [ZeroClipboard.js](http://code.ciaoca.com/javascript/zeroclipboard/) 复制到剪切板，记得在引入文件时不要省略 `type="text/javascript"`，否则会无法识别；初次之外，由于是利用 `Adobe Flash 和 JavaScript` 来实现，所以要保证浏览器是否禁用flash插件
    * IE8 关于抽奖无效，原因在与需要直接将指针的图片绑定函数，否则会报错

* 万人FPGA大赛新需求已更改，测试完毕【已上线】
    * 因为延长了活动时间，修改了活动时间，导航条的点击规则，新增弹窗告知，及活动公告修改
    * [万人FPGA大赛公告后台链接](http://www.eeboard.com/wp-content/themes/eeboard/api/fpga2017.php?act=notice&token=fpga2017exporttk)
* 泰克新示波器的申请试用新需求1【已完成】
#### 2017/09/25
* 万人FPGA大赛抽奖页面测试修改
* 万人FPGA大赛新需求修改
***
#### 2017/09/22
* 半导体英文版新增页面之大企业命题【已上线】
* 万人FPGA大赛抽奖页面测试，修改
#### 2017/09/21
* 万人FPGA大赛抽奖页面制作【已完成】
    * 申请测试
    * 抽奖程序的修改，以及活动分享的补充
#### 2017/09/20
* 万人FPGA大赛抽奖页面制作
* 半导体大赛中文版需求更改上线
#### 2017/09/19
* 半导体大赛中文版需求更改
    * 【首页】：单位重整，企业命题九宫格
    * 【专家委员会】和首页的图片一致，统一更换为圆形头像
    * 【合作机构】的logo重整，方便后续更换，之前是一张整图，目前已单张排列
* 2017mouser需求更改
#### 2017/09/18
* 2017Mouser大赛增加公告后台页面
    * 测试修改，已上线
* 半导体大赛中文版需求更改
***
#### 2017/09/16（加班4h）
* 2017Mouser大赛增加公告[后台](http://www.eefocus.com/activity/mouser2017_contest/backstage)页面 
    * 后台可编辑标题、链接；一条一回车，每条相对应
    * 点击提交即可保存，保存之后刷新页面，已存字段仍旧保留
    * 首页展示，有公告则展示，无则隐藏
#### 2017/09/15
* 2017Mouser大赛移动端修改、上线
* 初次接触[Atom](http://www.jianshu.com/p/b4c8479cfaa5)编译器，感觉良好
#### 2017/09/14
* 2017Mouser大赛功能优化及需求更改
    * 报名优化了 _模态框_ 形态，及每次反馈的字段信息，袁倩已确认
    
    * 增加了三者之间的 _跳转_ 功能：每次填完一类信息后保存，判断其他两项是否完成，如完成，提示如 _报名成功_ 等字段；如有未完成项，跳转至未完成项
    * 三者之间的跳转更改了之前的顺序跳转，目前情况为：如正常顺序填写，则顺序跳转，如未正常顺序填写，开始判断向未填写项跳转；若填写项为最后一项，无论是哪一项，如保存成功，反馈字段均为 _报名成功_ 等字段
    * 修复了点击【添加成员】会保存为上一条信息的修改状态Bug
    * 修复了初始化时，只要【开发平台】已填写，【项目信息】无论是否已填写，均为不可点击的Bug
    * 增加了点击【个人信息】时的 _登录_ 状态判断
    * 修复了添加新功能后的一些Bug，集中在 _事件绑定_ ，对特定的对象没有解除特定的事件
    * 测试通过、上线

* 2017Mouser大赛移动端
    * 立即报名（100%）
    * 申请测试
* **总结：**
    * 功能实现方面，大的方向是正确的，但是对于一些细节，运营并未提供确切并且正确的方案，比如，每次点击交互的反馈信息处理等，大部分是通过测试用例一步步改进，或者上线之后运营突然想到这个那个应该怎么样怎么样
    * 多次功能的更改， 导致并发了一些其他Bug，利用Bug解决新Bug
    * 多次添加事件绑定，导致事件绑定混乱，起初没有考虑事件解绑问题，导致一系列点哪儿哪儿失效的问题
    * 三大类之间起初是独立存在的，互不干涉，后来，运营说要在反馈信息里告诉用户是否已报名成功，所以增加了它们之间的耦合关联
    * 主要使用ajax的`GET`请求或`POST`请求，获取信息或者发送信息；主要是信息的 _增删改_ 功能
#### 2017/09/13
* 2017Mouser大赛移动端
    * 开发平台（100%）
    * 立即报名（90%）
* 2017Mouser大赛，优化弹出框，新增关闭、确认按钮
* Mouser线下活动抽奖插件制作
    * 之前已制作完毕，只需要更换奖品图片即可

#### 2017/09/12
* 2017Mouser大赛修复完毕，已上线
    * [大赛首页](http://www.eefocus.com/activity/mouser2017_contest/)、[开发平台](http://www.eefocus.com/activity/mouser2017_contest/develop)、[立即报名](http://www.eefocus.com/activity/mouser2017_contest/signup)
    * 兼容IE8样式
    * 新增在个人信息或团队信息触发时判断是否登录
    * 需求更改
    
* 2017Mouser大赛移动端
    * 大赛首页（100%）
#### 2017/09/11
* 2017mouser大赛测试、修改bug
    * 完善 _开发平台_ 、 _参赛项目信息_ 的数据交互功能
    * _开发平台_ 功能修改：至少选择一种产品，~~产品可以多选，产品型号为单选~~ 产品也为单选
* 例会
****
#### 2017/09/09（加班）
* 2017mouser大赛立即报名完善功能（100%）
    * 选择开发平台功能实现及数据交互，数据存储有误
    * 页面开发平台切图，填充内容及对应的链接
    * 兼容IE8处理
    * 头部导航完善、删除页面测试代码
    * 整合静态资源（css、images、js）等，提交Github，更新至测试环境

* 总结：
    * 三个主要页面的花费时间：
        * _大赛首页_ 新建及制作(10h)【周一、周二】
        * _立即报名_ 切图及功能需求确认【周三】
        * _立即报名_ 三部分报名功能实现交互及数据获取【周四、周五、周六】
        * _开发平台_ （3h）【周六】
        * 整合、上传、更新测试环境 （<1h）【周六】
    * 项目制作时间超出了预估时间，主要集中在 _立即报名_ 的功能重写
        * 项目启动之时，认为这一块会和去年的相差无几，功能重用即可
        * 项目设计确认之后，发现：无论是布局还是功能实现，都需要重新编辑
        * **参赛个人**，功能如下：
            * 初次加载，如未填写，正常填写，表单验证
            * 如已填写，填充信息，并禁止填写，显示【修改个人信息】并点击，方可修改
            * 修改提交，取值、发送后台、获取反馈、打印反馈
        * **参赛团队**，功能如下：
            * 初次加载，如未填写，同个人展示
            * 如已填写，展示已填写信息，隐藏表单，点击【添加成员】，可添加，填写表单信息、验证、提交、后台反馈，反馈信息每次添加都不同，最多三位成员
            * 如若已有三条信息，只展示已添加信息，其他隐藏
            * 点击【修改】，表单显示并插入要修改的表单信息，重新新改，后台反馈是否修改成功
            * 点击【删除】，所选信息后台反馈提示是否删除成功
            * 表单中【推荐人】，只要是第一次提交表单时，无论是否填写，后续新增、修改，都会禁止填写
        * **开发平台**，功能如下：
            * 至少选择一种产品，产品可以多选，产品型号为单选
            * 取值、提交、后台反馈，若成功，显示可修改按钮，其他禁止选择
        * **参赛项目信息**，功能如下：
            * 提交判断是否为空并提示，取值、提交、后台反馈
            * 修改反馈等同上
#### 2017/09/08
* 2017mouser大赛立即报名完善功能（70%）
    * 个人报名及团队报名功能数据交互已完成
    * 参赛项目信息数据交互已完成
* 使用 `$().submit(function(){})` 时要切记只能正对某一个form表单，切勿嵌套
* 常用分享插件 [JiaThis](http://www.jiathis.com/getcode/tool)
* 加班（3h）
#### 2017/09/07
* 2017mouser大赛立即报名完善功能（30%）
    * 个人报名表单判断功能晚上，团队报名表单逐步制作
    * 选择开发平台内容填充，由四大类新增为五大类 

* 2017年最新手机号码号段及座机验证
```
jQuery.validator.addMethod("phone", function(value, element) {
  var phone_no = /^(0|86|17951)?(13[0-9]|14[5678]|15[0-9]|166|17[0135678]|18[0-9]|19[89])[0-9]{8}$/;
  var tel_no = /^\d{3}-\d{8}|\d{4}-\d{7}$/; //电话号码格式010-12345678
  return this.optional(element) || (phone_no.test(value) || tel_no.test(value));
});

```
* 座机验证

```
 jQuery.validator.addMethod("telNumber", function(value, element) {
    var tel_no = /\d{3}-\d{8}|\d{4}-\d{7}/;
    return this.optional(element) || tel_no.test(value);
  });

```
* 主站活动跳转登录页面设置 
```
location.href = '/saml/index/login/?redirect=http://www.eefocus.com/activity/mouser2017_contest/signup';

```
#### 2017/09/06
* 2017mouser大赛 
    * 三大类之间切换功能已实现，使用了Bootstrap中的[标签Tab](http://www.runoob.com/bootstrap/bootstrap-tab-plugin.html)插件，重新书写了样式
    * _个人信息_ 类完成了 _个人_ 与 _团队_ 切换功能，并填充了各自的表单内容， _团队_ 新增可修改、可删除条目
    * 制作 _选择开发平台_ 和 _参赛项目信息_ 基本的内容布局
    * 【加班】（2h)
#### 2017/09/05
* 2017 Mouser 大赛
    * 首页主要内容已完成【3h】(100%)
    * 立即报名页面【3h】(20%)
* 半导体大赛需求修改（已确认）
#### 2017/09/04
* 2017 Mouser 大赛页面【5h】(40%)
    * 整体页面新建，导入常用静态资源，并且整体布局，需要考虑移动端布局，所以使用了Bootstrap
    * 通用导航，一二级菜单栏，使用组件化创建
* 关于**leads表单添加移动端适配**（之前在摩尔吧活动做过此功能，现整理如下）
    * `<script src="http://www.moore8.com/assets/js/aq_iframe_phone.js"></script>`
    * `aq_iframe_phone.js` 中包含了之前的方法 `aq_iframe_create(data)` ，所以使用 `aq_iframe_phone_create(data)` 对之前的方法调用也不会有影响
    * 是否创建 `iframe` 的 `width` 和 `height` ，改版之后可设置PC大小，移动端会自适应；也可不设置，如下代码
```
//new
aq_iframe_phone_create({
    id:"test",
    url:"<?php echo isset($iframe_url)?$iframe_url:'';?>"
});

//old
aq_iframe_create({
    id:"test",
    width:596,
    height:707,
    background:"url('<?php echo base_url('assets/img/survey-iframe-bg.png')?>')",
    url:"<?php echo isset($iframe_url)?$iframe_url:'';?>"
});


```

* 例会
****
#### 2017/09/03（加班）
* 半导体大赛需求更改（已完成）（4h）
    * [大企业命题](http://iasic.com.cn/proposition)页面以下需求，影响移动端
        * 按照分赛区对企业命题重新排序，增加新内容
        * 将首页大企业命题每个色块与大企业命题页面每个色块对应到有具体命题的分类处
    * 页面底部新增联系人，影响移动端布局
#### 2017/09/01
* fpga万人大赛增加子导航（已上线）
    * 需求1：增加下拉箭头（使用bootstrap下拉组件完成）
    * 需求2：页面跳转需要指定链接，已建议使用锚点定位（使用 `location.hash` 获取之后再通过 `$('html, body').animate({scrollTop: $(href).offset().top}, 1000);` 解决页面滚动问题；但是发现页面链接跳转有冲突，就直接放弃使用js做跳转，直接使用 `href` 做定位跳转）
    * 结果：1.添加下拉箭头，鼠标点击有效；2.本页跳转链接无需变化；3.页与页之间跳转链接才会有锚点：#指定位置（放弃使用js，页面跳转都会出现锚点名称）

*  泰克新示波器的申请试用新需求更改（已上线）
    * 需求1：[泰克新示波器](http://www.eefocus.com/activity/Tektronix/ontrail)增加视频追踪
    * 解决：判断用户登录情况，判断是否已填写表单，判断点击某一个视频并异步传给后台
    * 结果：可在后台查询用户点击某一个视频的id
#### 2017/08/31
* 半导体大赛中文版移动端bug修复
* fpga万人大赛 _开发平台_ 新增子导航栏
    * 多个个页面之间通过 **锚点** 跳转会出现问题，通过设置 `window.location.hash`获取 `href`并跳转，在测试环境自测不流畅，看线上情况。
* **关于git提交回滚问题**
    * 问题：在 `eeboard` 主分支 `master` 上，需要打包上线的项目中，掺杂了还处于 _测试阶段_ 的项目
    * 解决：使用 `git revert 版本号` 回滚，但是由于掺杂的项目是从私人分支合并过来的，需要强制回滚并向前一步 `git revert 版本号 -m 1`
    * 总结：关于 **[reset和revert的区别](http://www.cnblogs.com/itech/p/5188933.html)**

#### 2017/08/30
* 半导体大赛中文版移动端【100%】（3h）
    * 已申请测试
* fpga万人大赛新需求更改（已申请测试）
    * 大赛补助的规则变动
    * 开放导航栏 [项目展示](http://www.eeboard.com/bbs/forum.php?mod=forumdisplay&fid=190&filter=typeid&typeid=840)、[提交作品](http://www.eeboard.com/bbs/thread-97005-1-1.html) 链接
    * 更换banner
    * 第二周19题题目修改
    * 赛题介绍页面新增 _提交作品_ 文本及按钮
    * 赛题介绍新增子导航栏

#### 2017/08/29
* 半导体大赛中文版移动端（5h）
    * _合作_【100%】、_赛事简介_【100%】、_赛事服务_【100%】、_大企业命题_【80%】
* 例会

#### 2017/08/28
* 半导体大赛中文版移动端首页【100%】；(4h)
* 半导体大赛中文版移动端 _合作_【100%】、_赛事安排_【90%】；（3h）
    * 更改PC端的布局，使之适应移动端布局
    * 使用 _百分比_、_高度自适应_、_字体缩放_ 等方式
    * 主要通过 _媒体查询_ 设置常用断点
 * **思考：** 
     * 能否从设计PC端样式就着手考虑移动端的布局（**设计页面标准可参考前端开发常用框架标准，如 _[Bootstrap](http://www.bootcss.com/)_**）；
     * 使用 _css3_ 新技术,需要考虑 _IE8兼容_ 问题，是否可以淘汰（**IE8和IE9是新旧技术的分水岭**）[市场各大浏览器占比率](http://tongji.baidu.com/data/browser/)，IE8占比十分之一左右，而且逐渐在减少；根据运营**钱玉峰**2017年前半年数据表明，IE8占网站总流量的 **2%** 左右；
     * 考虑到现在以及将来，移动端比重势必会增加，是否考虑在移动端制定一系列初步开发标准，并使之完善；（**移动端浏览器兼容取舍问题**）
****
#### 2017/08/25
* 半导体大赛中文版移动端首页（50%）；(4h)
* 第三代半导体创新创业大赛-长三角赛区页面测试修改，已上线；(2h)
#### 2017/08/24
* 第三代半导体创新创业大赛-长三角赛区页面测试修改
* fpga大赛第四周限时题增加，申请测试并修改
* 半导体大赛英文版需求更改

#### 2017/08/23
* 第三代半导体创新创业大赛-长三角赛区页面（100%）；(8h)
    * PC+移动端已完成，已申请测试；
    * [首页](http://www.eefocus.com/activity/semiconductor)、[简介](http://www.eefocus.com/activity/semiconductor/)、[命题](http://www.eefocus.com/activity/semiconductor/proposition)
#### 2017/08/22
* 半导体大赛英文版PC端+移动端（100%），申请测试+已上线；(6h)
    * [首页](http://en.iasic.com.cn/)、[简介](http://en.iasic.com.cn/introduction)
* 第三代半导体创新创业大赛-长三角赛区页面;

#### 2017/08/21
* 半导体大赛英文首页PC端+移动端（100%）;
* 半导体大赛英文大赛简介PC端（100%）+ 移动端（80%）;(_8h_)
***

#### 2017/08/18
* 半导体大赛英文首页PC端（90%）;(_4h_)
* 万人大赛第三周限时题上线；
* 爱板论坛插件修改leads表单，未解决，原因：需要刘卓在移动端模板里添加按钮入口；
* 半导体大赛中文版移动端：六个页面，首页布局在移动端需要大幅度地变更，预估时如下：
    * 首页（1.5d）;
    * 其他5个页面（2d）;
* 半导体英文版移动端（2d）; 

#### 2017/08/17
* 第三代半导体创新创业大赛-长三角赛区页面; 
    * _大赛介绍_ PC已完成（99%）；_大赛命题_ PC已完成（99%）；移动端已完成（95%）；
    * 待做：大赛首页（今天下午已确认设计稿）

* 万人FPGA大赛更换第三周限时题并增加新需求；

#### 2017/08/16
* 第三代半导体创新创业大赛-长三角赛区页面;
    * 大赛介绍PC端、移动端（80%）；
* 提交FPGA万人大赛第四周选择题，申请测试并修改；
* 例会（2h）;
#### 2017/08/15
* 第三代半导体之大企业命题需求更改（已完成）；
* NXP视频生态圈内容更新（已完成）；
* 是德汽车电子页面增加内容；
* 2017Mouser大赛页面制作会议（1.5h);
* 第三代半导体创新创业大赛-长三角赛区页面;
    * 新建页面，统一静态资源，新建导航和banner；
#### 2017/08/14
* 提交FPGA万人大赛第四周选择题，等待测试；
* 摩尔吧首页qq群信息修改;
* 是德页面需求更改；
* FPGA新增活动公告、获奖名单上线；
* 第三代半导体之大企业命题需求更改；
* 了解并熟悉Markdown语法规则；
#### 2017/08/11
* FPGA万人大赛添加活动公告及获奖名单提交测试
* 半导体中文版需求更改
    * 首页banner新增“芜湖”；
    * 大赛命题增加iasic大logo；
* 提交FPGA万人大赛第三周选择题；
* 帮助新同事了解工作流程
    * 了解eeboard的申请测试流程；
    * 了解edm的制作；

#### 2017/08/10
* 修复半导体中文版所提bug
    * 浏览器顶部的菜单栏，工具栏等都选上，banner的下部被遮挡。
        * 原因：浏览高度不足，内容太多；
        * 解决办法：取浏览器可视高度，决定是否取消全屏滚动，并单独为此设置媒体查询
    * 页面上不能点击的地方鼠标上移是小手的形状，例如大banner图上的地区名称。
    * 关于火狐和IE可以打开禁止打开页面的bug
         * 原因：火狐和IE解决顺序与谷歌不同
           Chrome