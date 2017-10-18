**[>返回成员列表](Members)**

# TODO List
* 爱板资料下载优化
* QQ机器人
* 短信自动提醒/通知功能
* stepfpga改版
* 用户注册登录优化（上线时，后台激活方式改为自动激活）

# Log Book

#### 2017/10/17
* 用户注册优化
    * 邮件激活成功页，邮箱自动跳转、邮箱隐藏
    * 手机密码找回问题修改
    * 注册失败问题：Pi::user()->getCount 只检查激活用户是否存在，与未激活用户重名时失败
* 小脚丫引脚分配问题整理，已邮件老吴，等确认
* 爱板fpga万人大赛报名失败：与非表单问题
* 罗姆项目修改方案讨论

#### 2017/10/16
* 用户登录注册优化
    * 找回密码改为分两步，分为两个表单提交，修改后台逻辑
    * 新增文案，po转mo后需要到后台清除缓存生效
* Moore8 罗姆视频项目
    * 在原来课程页面上修改（未登录时的展示），删除需要用户登录的相关操作，视频观看以弹窗的方式或新加一个观看页面，需求待定
* 小脚丫改版：状态栏展示、文件操作提示

---

#### 2017/10/13
* 小脚丫改版
    * 开发板以及芯片上引角名未定义（找老吴确认）
    * 引脚分配操作问题：input/output 怎么选择（找老吴确认）
* Moore8 罗姆视频项目讨论（不登录直接观看）
* 用户登录注册优化
    * 找回密码分两步：js or 两个表单的方式

#### 2017/10/12
* ADI调查表单调整上线
* 用户登录注册优化
    * 解决开发环境sso配置问题
    * sso用户登录异步验证接口
        * 原用户名判断逻辑：11位数字为手机号，带 @ 符号为邮箱，否则为用户名
        * 数据库操作：eefocus\lib\Auth\Source\MySQL.php（登录相关）、eefocus\lib\User\（其它自定义model）
    * 取消用户注册确认密码
    * 上线时需要到后台把激活方式改为自动激活

#### 2017/10/11
* Moore8 微信分享图片展示问题
* stepfpga下载页、完善文件操作的交互、仿真功能
    * 文件list样式待调整，添加的删除icon & 文件名过长时的展示
    * 文件名较长时编辑器tab样式待调整

#### 2017/10/10
* 入口服务器nginx配置方式过滤代理IP
    * 注释配置：proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; 注释之后各站点服务器上日志记录的都是真实IP，代理IP只在入口服务器上可以获取；若要在站点服务器上得到代理IP，需要放开注释在站点服务器上重新处理X-Forwarded-For的值
* 爱板fpga万人大赛名单：分时间段添加假数据
* 例会

#### 2017/10/9
* stepfpga编译、运行交互 & 运行结果展示

#### 2017/09/30
* Moore8 NXP技术日直播第一期手机端显示bug修复
* eeboard线上服务器无法访问问题
    * 推测是memcache连不上或是出错等原因导致所有数据都从数据库读取，数据库压力太大
    * 尝试添加一台memcache服务器，存储时会根据不同key hash到不同的服务器，当有一台故障时，将会转移到另外一台
    * 添加memcache服务器没有解决问题，记录memcache日志分析
* IP统计带了高防代理IP的问题
    * D5 框架内部IP获取优先级：HTTP_CLIENT_IP、HTTP_X_FORWARDED_FOR、REMOTE_ADDR
    * moore8：REMOTE_ADDR
    * 准备测试nginx配置方式过滤代理IP

#### 2017/09/29
* d5 广告日志数据异常
    * IP数据原来单条的都变成两条，昨天加了阿里服务的问题，把代理IP带上了
    * 其它网站的IP统计也会存在此问题
* eeboard线上服务器无法访问问题
    * 后台跳转到wordpress版本更新：可能是之前攻击导致的memcache缓存数据问题，清除缓存即可
    * mysql processlist中出现unauthenticated user：DNS反查速度慢或者是dns问题，增加skip-name-resolve配置禁用解析
* stepfpga编译、运行异步交互功能

#### 2017/09/27
* sendy 邮件反馈信息
    * 垃圾箱、退订的信息收集是针对amazon ses的。目前用公司自己的邮件服务，这些信息需要处理邮件日志获取
* 数据平台会议讨论
    * 邮件状态数据收集
    * 部分字段不准确或未收集
* stepfpga编辑器多文件展示，样式主题调整
    * 光标位置展示问题，js引用顺序问题

#### 2017/09/26
* sso git与线上代码不同步问题
    * develop相对master较新，但是都与线上有差异
    * 需要在git上开个分支同步线上代码
* stepfpga侧边栏文件管理，遗留一个dropdown的样式问题未解决
* 用户注册登录流程讨论
    * 图片验证码只在接收短信时使用，短信收到后不会再验证
    * discuz用户名限制 3-15 位，PI中集成discuz时修改了限制为 1-255 位

#### 2017/09/25
* sendy api
    * https://sendy.co/api
    * 邮件组订阅管理、创建发送任务
* stepfpga 改版
    * 补充[需求文档](https://github.com/eefocus/stepfpga/wiki/%E6%94%B9%E7%89%88)
    * 文件管理的展示问题
        * 改版之后重新分类，找老吴确认映射关系
* 例会

---

#### 2017/09/22
* 万人fpga大赛添加我的中奖列表，修改抽奖次数更新bug
* 数据平台PI后台
    * 数据处理流程
        * Collection 从数据源获取数据
        * Preprocess 处理数据源得到的数据
        * Business 处理完的数据映射到数据中心统计表中，基本都在business edm表中
    * 任务：绑定数据来源与目标，配置字段映射关系，更新数据（即数据数理操作：Collection、Preprocess、Business）
    * 模型实例：对应数据处理流程中三种模式的处理实例
    * 数据来源：数据库或远程日志文件（目前只有针对老系统edm的处理：stat.local.eefocus.com）
* 31开发环境更新了account和sso代码后报错
    * 调试后发现缺少配置文件，同步21的配置文件

#### 2017/09/21
* 爱板相关阅读显示问题
    * 当前分类获取子分类，需求显示相同顶级分类下的相关阅读
* 万人大赛抽奖接口调整并添加获奖列表
* 线上统计处理流程梳理，并补充[文档](https://github.com/eefocus/tools/wiki/data-platform)
* 用户系统中所有用户的from字段为空或'eeboard'，最新一条'eeboard'的记录时间为2014-07-18
    * 代码中整个注册流程没有保存来源相关的逻辑
    * 从不同网站点击注册时的app参数作用是完善资料的表单key

#### 2017/09/20
* 数据平台
    * edm
        * 目前使用sendy三方平台代码，购买、升级收费，部署在119上，做过修改但没有文档及版本改动说明
        * 自动更新用户组的需求要改动sendy源码或直接修改数据库，待验证
    * 数据中心PI系统
        * 后台有一些业务数据操作，具体功能待确定
        * 统计数据查看
            * 用户数据汇总，每个用户一条记录
            * 用户行为统计（通过各网站部署js统计）
            * edm打开、点击统计
    * 线上统计处理流程梳理中
* 爱板Jsonp接口问题
    * 文章图片调用的 get_the_post_thumbnail 函数，带有<img>标签

#### 2017/09/19
* stepfpga万人大赛抽奖
    * 邀请、抽奖、数据导出
    * 目前报名用的与非表单，本地没存报名数据。改为在被邀请人报名时加入邀请人的报名记录
    * 逻辑写在报名成功后的redirect回跳中，添加token验证来源
* stepfpga改版进度回复，之前缺少一个开发板管脚分配的external页一直没给，已邮件老吴

#### 2017/09/18
* 内网服务器都挂了（跳电），重启后有些环境访问有问题，部分服务没启，已加入启动项
* 用户系统短信模块 SendCloud 调试（已完成）
    * SendCloud接口与云片的差别较大，统一原系统中api接口短信发送的参数
    * 语音只能发送验证码，接口参数基本一致
    * 接口发送key对应模板ID在配置文件中，目前只有验证码 'default' => '{sendcloud-templateid}'
* D5需要增加GA中QQ来源统计，查了下D5目前没有推广功能，手动粘贴推广建议运营加参数的方式统计，在ga中已测试能统计到url参数 http://www.datasheet5.com?da_from=qqgroup
* 短信通用模块调研
    * 可以放在目前sms模块中以api的形式提供发送服务
        * 需要定义发送接口（目前使用过的云片和sendcloud发送接口参数差别大）
        * 加密方式：Basic HTTP authentication，PI中 以/api方式提供的接口 已集成权限认证，通过nginx配置。用户名密码通用，目前调查表单是以这种方式访问接口
    * 短信模板以后台或配置文件的方式管理，模板一般都需要到短信平台审核通过后才可使用
	* 运营有自动发通知的需求，想要后台可以编辑内容
        * 模板固定，修改模板中变量的形式：不需要审核
        * 整个通知内容需要修改的形式：需要到短信平台审核，审核过程中发送可能会有问题，可以新建模板审核通过后绑定到新模板的方式
* 例会

#### 2017/09/15
* QQ机器人自动应答测试
* 用户系统短信模块添加SendCloud支持（注册、修改密码、绑定/解绑手机）
    * SendCloud账号需要企业认证，已让微微进行认证
    * 短信签名（与非网）审核完成
    * 短信模板，验证码模板审核通过
    * SendCloud 短信以及语音发送部分代码已完成，待调试

#### 2017/09/14
* D5 TI链接浏览器中跳转过程看不到doubleclick，运营那边需要给客户证明
    * php get_headers 方法无法获取头部，服务器做了屏蔽
    * 通过 wget --debug http://www.datasheet5.com/ihs/NE555P/21286892/TI 获取整个跳转过程截图作为证明
* [QQ机器人](https://github.com/eefocus/datasheet5/wiki/QQ%E6%9C%BA%E5%99%A8%E4%BA%BA) 调研测试

#### 2017/09/13
* mouser数据抓取（完成）
    * 抓取IP失效，批量获取代理IP，抓取105条数据大概用了200个代理IP
* 修复 moore8 讲师收益未计算的bug
* 微信登录（完成）
    * 微信认证通过，测试redirect_uri错误
    * 授权回调域必须配置完整域名 sso.eefocus.com
    * 目前绑定关系表只保存了 open_id，is_bind字段的功能未实现
    * 上线流程：去除手机微信登录按钮，修改config/oauth.php

#### 2017/09/12
* D5 参考设计、[TI PDF 链接更新](https://github.com/eefocus/datasheet5/wiki/ti-pdf-update)
* mouser数据抓取（进行中，代理抓取速度较慢）
    * Mouser网站有防抓取机制
    * 测试伪造IP以及浏览器均无效
    * 从网上找代理IP，测试可以抓取，抓取时发现一抓就被封，考虑自动化判断失效方式
    * 自动化脚本完成，抓取进行中

#### 2017/09/11
* 爱板经验移动端
    * 用户信息目前逻辑：本地保存了username,nickname，用户中心更新时同步，头像直接从用户中心获取
    * jsonp问题：不支持post
* 用户注册
    * 取消邮箱激活，后台配置将激活方式改为自动激活
    * 注册优化的功能流程已完成，待确认设计图之后修改前端

#### 2017/09/08
* 配合前端调整爱板经验的api接口
* 微信登录测试，链接错误
    * 微信开放平台账号未认证开发者，通知微微申请认证
* d5 TI PDF链接问题排查
    * 老库下载展示
	    * 官方下载，即关联广告
		* 立即下载，即本地PDF
		* PDF下载，无关联广告时显示（datasheet_url）
	* 新库下载展示
	    * 官方下载，即关联广告
		* 立即下载，即本地PDF
		* PDF下载，无本地下载时显示（datasheet_url_ihs）
    * 针对TI厂商，老库的datasheet_url和新库的datasheet_url_ihs 参数都有问题，新库是从 datasheets360 抓取的
* 开始用户注册优化（合并邮箱，手机）

#### 2017/09/07
* 用户系统leads表单回填问题
    * 目前逻辑
	    * 表单内容都会进行回填，邮箱等敏感字段除外
        * 是否需要强制更新用户资料
            * 显示让用户修改或不显示自动填充用户中心的值
* 爱板经验频道移动端优化
    * api接口：经验列表
* 网站微信登录调研
    * 微信登录方式
        * PC 扫描微信二维码登录（需要微信开放平台账号，并且进行开发者认证）
        * 移动端非微信浏览器，暂时无法直接通过微信登录
	    * 移动端微信浏览器，可获取微信用户openid自动登录（通过公众号）
	* 与非公众号
	    * 申请开发者之后，若启用服务器配置，公众号后台的自定义菜单以及自动回复将无法使用
* 目前网站的登录
    * 程序中已有部分微信登录相关的代码，配置做了注释（not yet completed），暂时不知道完成到什么程度，待测试

#### 2017/09/06
* d5监测代码问题排查
    * 关联广告TI 厂商ID 6887，6888 链接正常
    * 参考设计分本地数据库和sf远程调用，更新本地数据库监测代码，sf远程调用通过程序手动添加
    * 修改参考设计监测代码并上线，清除memcache
* 爱板下载需求讨论
    * 本次版本改动：添加资料、文档搜索，文档与资料目前是多对多的结构，无法关联所属资料的分类，文档搜索暂时不做分类筛选
    * 目前的文档通过下载插件的方式上传，然后在文章通过 shortcode 关联，后台操作不方便，希望改为文章中添加下载文档，改动比较大，放在下一版单独修改
* 用户系统leads表单回填问题（调查中）
    * 是否需要强制更新用户资料
        * 选择否，在3个月内更新过并且填写完整的，则不显示用户中心的字段，自动填充

#### 2017/09/05
* moore8 ga事件跟踪代码上线，添加pageview可变逻辑（后台统计代码配置）
* 经验频道移动端优化
    * 简单熟悉了一下爱板经验系统（CI）
    * 调整经验频道jsonp接口（爱板wordpress用）
    * 爱板wordpress添加相关资讯接口（经验频道用）
* 用户系统注册登录修改需求讨论
    * 合并邮件手机注册
    * 添加微信登录（PC）
    * 昵称不可改问题
    * leads回填问题

#### 2017/09/04
* Moore8 添加ga事件跟踪，根据上次的整理调整事件参数，已提交测试
* 开始爱板相关阅读及移动端优化需求
    * 时间比较久，整理之前的开发进度，目前PC相关阅读已完成（bbs & 经验对应接口已上线）
    * 配合前端先进行经验频道的移动端调整

#### 2017/09/01
* 继续 stepfpga 编辑页交互修改
    * 多文件tab展示
* Moore8 ga统计事件追踪wiki整理
    * 用户行为和流失情况
        * behavior flow：以page流的形式展示
        * event flow：以事件流的形式展示
    * 页面访问情况可根据正则筛选url
    * 网页跟踪（已有）：ga('send', 'pageview');
    * 事件跟踪（待添加）：ga('send', 'event', [eventCategory], [eventAction], [eventLabel], [eventValue], [fieldsObject])；
        * category、action 为必填
        * 详细说明：https://support.google.com/analytics/answer/1033068#Anatomy

#### 2017/08/31
* 继续 stepfpga 编辑页交互修改
    * 编辑器展示及光标位置问题：字体不兼容 Yahei
    * 多文件tab展示时tab宽度自适应待解决（js）
    * 编辑器主题筛选 https://github.com/ajaxorg/ace-builds/tree/master/src

#### 2017/08/30
* stepfpga 通用部分及编辑器页面改版
    * 弹框及一些细节的部分外包页面没有给出，先做记录，最后统一修改样式

#### 2017/08/29
* 补充数据中心文档
    * 数据中心处理 https://github.com/eefocus/tools/wiki/data-platform
	* js追踪使用 https://github.com/eefocus/data-platform/wiki
* 爱板网周末无法打开问题
    * 主题目录字段：stylesheet（缓存使用memcache）
* 例会，座位调整
* stepfpga
    * 标签输入框自动提示功能

#### 2017/08/28
* 爱板网周末无法打开问题讨论排查
    * 空白页问题：主题禁用（sso相关引用写在了主题中）

#### 2017/08/25
* D5器件厂商数据导出脚本 (0.36)
```
/opt/vhosts/www.datasheet5.com/xingyu/datasheet5/deployments/mfr_script/part/mfr.php
```
* 用户行为记录 - JS追踪
    * git仓库
        * 数据中心(center.eefocus.com)，线上代码是20130709，更新脚本是svn，可能不是git仓库 https://github.com/eefocus/data-platform
        * 数据中心处理脚本 https://github.com/eefocus/tools
    * 使用方法
        * 引用js http://global.stats.eefocus.com/asset/js/api.js
        * 调用js方法insertAccessRecord， 参数(page,action,type,param1,param2,param3,uid)
    * 下周准备在用户中心wiki中补充相关处理文档 https://github.com/eefocus/data-platform/wiki

#### 2017/08/24
* eeboard 下载页面需求梳理
    * 之前开发到一半，卡在前端，现在前端重新开始，时间间隔太久，需求及开发进度需要重新梳理
    * 部署了开发环境 ( 0.37 ) ，发现线下数据被重置过，使用脚本修改下载插件短代码数据
    * 补充文档 https://github.com/eefocus/eeboard/wiki/plugin-download-monitor
* discuz论坛多分类插件
    * 发现问题：展示帖子列表时，二次查询组装帖子列表，覆盖全局变量，每次展示列表discuz内部逻辑依然会执行，大范围使用影响性能
* 用户行为记录 - JS追踪 (准备开始)
    * 通用JS
        * http://global.stats.eefocus.com/asset/js/api.js insertAccessRecord

#### 2017/08/23
* 测试环境st下载文档打开报错( Thread stack overrun )
    * 解决：修改mysql配置，同线上一致 thread_stack设置为512K
* st社区下载文档排序问题，做了特殊处理：按左侧分类排序，其它社区均按时间排序
* 主站作者列表评估，模板可在tag页基础上稍做改动，移动端自动跳转(/m)需在nginx另做配置，参考tag配置 /etc/nginx/sites-enabled/eefocus_mobile_rule
* discuz论坛多分类插件
    * 理解插件代码（进行中）
    * 后续：主题分类与插件分类筛选冲突问题需要解决，展示根据编辑的需求做调整

#### 2017/08/22
* discuz 分类多选调研
    * 插件方式：discuz插件中心已有类似插件，但存在一定问题，需要购买之后再做修改，分类单独创建，非主题分类( http://addon.discuz.com/?@xj_sort.plugin )
    * 分类信息方式：discuz自带功能，可自定义分类及表单值，默认只展示大分类。发贴分tab展示，用户可能不会去选，需要修改发贴相关流程，自定义帖子列表模板进行筛选(template/default/forum/forumdisplay.htm)，参考：http://www.discuz.net/thread-2688424-1-1.html
* discuz 插件安装问题
    * 问题：购买的插件安装后部分文件删除，无法二次开发或复用
    * 解决：注释插件相关删除代码，source/admincp/admincp_plugins.php
    ```
    //478行注释即可 
    //cloudaddons_clear('plugin', $dir);
    ```

#### 2017/08/21
* qq，微信分享缩略图显示问题排查
    * 微信分享：新版本微信必须对接微信公众平台才能带图片、描述等信息
    * qq分享：优先抓取一张300-400高宽的图片做为缩略图，也可以手动指定
    * 解决方案
        * 微信分享：需要申请公众号，对接sdk
        * qq分享：目前通用头部用了一张300*300的二维码，缩小二维码比例即可自动从文章中抓取
* stepfpga 通用头尾，侧边栏交互开发（进行中）