**[>返回成员列表](Members)**

# Schedule
* Long term
    * __主动沟通__
    * 逐步解决网站系统的安全性和可维护性问题
    * 招募新成员，优化工作任务分配
    * 组织更多的内部知识分享活动
    * 所有站点HTTPS化
* Short term
    * 设计一个练习项目，为部门小伙伴儿提供一个了解、实施新技术的平台
    * 整理运维文档
    * 解决爱板网链接随机跳主页的问题
    * 统一日志管理
    * 建设数据平台

# Log Book

#### 2018/01/09
* IDH项目讨论
* 主站修改讨论
* 部门例会

#### 2018/01/08
* 讨论项目进展
    * 爱板网WordPress升级
    * 电路城改版
    * IDH项目待讨论
    * 主站修改待讨论
* 讨论招聘进展

----

#### 2017/12/28
* 分享`第三方开源软件升级介绍`

#### 2017/12/27
* 评估[升级单点登录SimpleSAMLphp](/eefocus/sso/wiki/Upgrading-SimpleSAMLphp)
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 合并**赵蜜**代码，解决了两个页面错位的问题
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 合并**卢朋**的Pull Request，尝试用Nginx替换爱板网用的Apache
* 整理近期网站升级的材料，准备先分享一次

#### 2017/12/26
* 评估[升级单点登录SimpleSAMLphp](/eefocus/sso/wiki/Upgrading-SimpleSAMLphp)
    * 在代码比对过程中发现
        * 定制化修改很多，尤其是针对NodeJS项目的适配
        * 软件升级变动大，`SAML2`已经独立成composer中的包
    * 需要重新看软件文档及代码实现，预期工作量增大

#### 2017/12/25
* 部门例会
* [升级社区论坛Discuz版本](/eefocus/deploy/wiki/Upgrading-Discuz)
    * 合并代码，准备上线

#### 2017/12/22
* 评估[升级单点登录SimpleSAMLphp](/eefocus/sso/wiki/Upgrading-SimpleSAMLphp)
    * 初始化新版本代码分支
    * 比对、标记定制代码

#### 2017/12/21
* 知识分享：[分享一些生产力工具](Knowledge-Sharing-donglijun-20171221)

#### 2017/12/20
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 尝试优化爱板网访问速度慢的问题
        * 调整`cpu`、`memory`相关的参数
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 尝试定位爱板网随机跳主页问题
* 评估[升级单点登录SimpleSAMLphp](/eefocus/sso/wiki/Upgrading-SimpleSAMLphp)
    * 版本确认和历史文档收集

#### 2017/12/19
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 构建数据库、缓存等中间服务，为单机开发环境提供更灵活的选择
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 尝试定位爱板网随机跳主页问题
    * 优化登录部分代码

#### 2017/12/18
* 部门例会
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 构建数据库、缓存等中间服务，为单机开发环境提供更灵活的选择

#### 2017/12/15
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 升级插件到最新版，兼容`4.9.1`
    * 升级合并基本完成，下一步需要前端介入完成`eeboard`主题的兼容性修改

#### 2017/12/14
* 项目进度安排
    * 电路城改版
    * 常规商业项目分派
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 完善升级文档

#### 2017/12/13
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 移除标签云相关的定制代码，定制需求应该通过函数参数传递，避免修改原生代码
    * 更新文档
* 定位爱板网文章阅读数不准确的问题
    * 排除`wp-postviews`插件的bug，基于`memcache`的`object cache`嫌疑很大，用`redis`方案代替

#### 2017/12/12
* 部门例会
    * 项目按时交付，按照评估时间点交付，瑞琴每周统计项目的按时交付率
    * 继续强调代码自测，QA每周统计项目Bug数据
    * Wiki日报及时写
    * 重申请假、加班要提前申请，邮件抄送瑞琴
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 修复SSO集成中部分问题，可以正常登录及更新插件

#### 2017/12/11
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 重构SSO集成部分逻辑，整合到`mu-plugins`

----

#### 2017/12/08
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 审查并合并差异代码
    * 重构部分定制代码，尽可能消灭侵入式修改

#### 2017/12/07
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 审查并合并差异代码
    * 重构部分定制代码，尽可能消灭侵入式修改

#### 2017/12/06
* 评估[升级爱板网WordPress版本](/eefocus/eeboard/wiki/Upgrading-WordPress)
    * 标记所有定制代码
    * 尝试升级

#### 2017/12/05
* 部门例会
* 了解下爱板网使用的WordPress情况

#### 2017/12/04
* [升级社区论坛Discuz版本](/eefocus/deploy/wiki/Upgrading-Discuz)
    * 复测整个升级流程，整理升级文档，交付测试

----

#### 2017/12/01
* [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)
    * 修复视频无法显示的Bug
* 爱板网周年庆活动讨论
    * 论坛增加操作积分的接口，满足本次及后续活动的需求
    * 商城增加秒杀功能
        * 支持单商品多时段秒杀
        * 支持秒杀倒计时，保证秒杀前不能购买
        * 支持秒杀资格，当前需求为填写leads表单
    * 转盘抽奖送周年币
        * 去年的活动已经开发了功能，确保可以重用，避免以后类似活动重复开发

#### 2017/11/30
* [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)
    * 合并代码，准备上线
* [升级社区论坛Discuz版本](/eefocus/deploy/wiki/Upgrading-Discuz)
    * 初步合并完成

#### 2017/11/29
* [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)
    * 测试完成，发现一处被覆盖的定制代码
* [升级社区论坛Discuz版本](/eefocus/deploy/wiki/Upgrading-Discuz)

#### 2017/11/28
* [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)
    * 提交测试
* [升级社区论坛Discuz版本](/eefocus/deploy/wiki/Upgrading-Discuz)
    * 各社区代码是统一的，先基于ST社区做升级测试

#### 2017/11/27
* [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)
    * 补充缺失的`Hacked for SSO`注释
    * 升级初步完成，进入测试阶段
* 讨论数据平台长时间没有更新EDM数据的解决方案
    * 更新脚本从2016年7月开始就没有正常运行
    * **星宇**发现定时脚本有逻辑Bug，导致统计数据一直是不准的
    * 暂定先不修复历史统计数据，只恢复缺失的Sendy统计数据，并修复脚本逻辑问题

----

#### 2017/11/24
* 电路城移动端改版开发工作规划
    * 分成两阶段实施
        1. 基于现有的PC架构，开发移动端：功能代码尽可能重用；模板和样式独立于PC端
        2. 调研基于Vuejs的新的架构方案，重构PC端和移动端，作为电路城2.0版本
    * 任务分配
        * **刘雷**主要负责后端功能开发和新架构调研
        * **杨涛**和**赵蜜**主要负责前端开发，保证优先级高的商业项目进度前提下，每天上午时间分配做电路城开发
* 服务端开发任务梳理和规划
    * 多个项目都有内容发布和管理的需求，但是平台众多，缺乏通用的产品
    * 一个名片管理的后台需要开发
    * D5元器件抓取的脚本需要优化，可以基于nodejs的抓取方案重构，不再依赖外包
*  [升级爱板网论坛的Discuz版本](/eefocus/eeboard/wiki/Upgrading-Discuz)

#### 2017/11/23
* [升级bbs.cirmall.com的Discuz版本](/eefocus/cndzz/wiki/Upgrading-Discuz)
    * 验证一个不能修改站点公告的Bug
        * 不是论坛升级的Bug，是用户注册升级时候的Bug一起的数据错误，通过更新数据库修复
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 合并`www-openhw-org`
    * 合并`www-eefocus-com`和`www-eefocus-com-article`

#### 2017/11/22
* 排查电路城附件不能下载的故障
    * 发现`download.cirmall.com`在七牛上的CNAME设置和DNSPod上不一致
        * 七牛：`7d9nap.v1.com.z0.glb.qiniudns.com`
        * DNSPod：`7d9nap.v1.dl.z0.glb.qiniudns.com`
    * 需要确认变动是发生在我们这边还是七牛方面
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 排查`www-cirmall-com`在Windows上运行错误问题
        * `node_modules`目录下包含大量`._`开头的文件，应该是Mac系统生成的，全部删除即可
* [升级bbs.cirmall.com的Discuz版本](/eefocus/cndzz/wiki/Upgrading-Discuz)
    * 合并代码上线

#### 2017/11/21
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 修复`www-cirmall-com`登录问题
* [升级bbs.cirmall.com的Discuz版本](/eefocus/cndzz/wiki/Upgrading-Discuz)
    * 修复升级不完善的地方
    * 部分定制代码处没有添加注释，顺便补充完整

#### 2017/11/20
* 部门例会
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 合并`www-openhw-org`的集成代码
* [升级bbs.cirmall.com的Discuz版本](/eefocus/cndzz/wiki/Upgrading-Discuz)

----

#### 2017/11/17
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * Windows上运行`www.cirmall.com`还存在问题，需要继续调试
* 尝试升级`bbs.cirmall.com`的`Discuz`版本

#### 2017/11/16
* 简历筛选
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 集成`www.cirmall.com`

#### 2017/11/15
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 讨论集成
        * `bbs.cirmall.com` - 完成
        * `www.cirmall.com`
        * `www.openhw.org`

#### 2017/11/14
* 部门例会
* 电路城移动端改版规划及前端技术分享

#### 2017/11/13
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 集成`www.datasheet5.com`

----

#### 2017/11/10
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 完善Windows适配，增加集成网站
        * `analog.eefocus.com`
        * `ledlight.eefocus.com`
        * `linear.eefocus.com`
        * `microchip.eefocus.com`
        * `rf.eefocus.com`
        * `tensilica.eefocus.com`
        * `www.infineonic.org`
        * `www.openhw.org`

#### 2017/11/09
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 社区代码适配完成，已集成网站包括
        * `www.stmcu.org`
        * `www.nxpic.org`
* 电路城移动端改版讨论
    * 和运营部门确认最终效果图，**彦青**根据讨论结果完善设计

#### 2017/11/08
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * `comm.eefocus.com`适配完成

#### 2017/11/07
* 部门例会
* 电路城移动端改版内部讨论
    * **彦青**根据讨论结果完善设计，跟运营确认需求变动
    * **刘雷**本周完成技术选型和开发时间预估
    * **杨涛**和**赵蜜**协助参与开发
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 开始适配社区中心和多媒体中心网站`comm.eefocus.com`

#### 2017/11/06
* 摩尔吧外包设计讨论
    * 由贵贵整理汇总修改建议
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)

----

#### 2017/11/03
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 社区的环境较为复杂，作为下一步适配目标

#### 2017/11/02
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 把爱板网商城依赖的coolphp框架集成到代码目录，简化部署
    * 移除`eeboard/webinar`，确认已弃用

#### 2017/11/01
* 部门例会
    * 强化工作环节的要求
        * 页面设计需要做详细标注
        * 开发交付测试的内容，必须经过自测
        * QA在每次测试完毕，提交汇总情况
    * 基于Docker的开发环境规划
        * 需要更广泛地测试和后续改进

#### 2017/10/31
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 增加启用Nginx配置文件的脚本工具
* 面试
    * UE+产品 - 经验丰富，容易沟通
    * UI - 经验不足
* 摩尔吧改版（外包）评审
    * 需要结合PPT再做内部评估

#### 2017/10/30
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 后续规划
        * 适配所有网站
            * 精简单个镜像，只安装必要的依赖
            * 基于PHP的网站，尽可能适配5.6版本
            * 在适配过程中，解决碰到的代码bug，完善数据和配置文件
        * 重构部署工具，支持自动化部署
        * 探索更多的应用场景
            * 自动化测试
            * 日志收集
            * 集群编排

---

#### 2017/10/27
* 简历筛选
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)

#### 2017/10/26
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 完成Windows系统适配
    * 架构调整
    * 修复一些Bug

#### 2017/10/25
* [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * 适配Windows系统的部署脚本

#### 2017/10/24
* 知识分享：重构与非开发环境
    * [Docker专题](Docker)
    * [基于Docker重构与非开发测试环境](Development-Environment-Based-On-Docker)
    * [构建第一个镜像](Customize-A-Docker-Image)

#### 2017/10/23
* 部门例会
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 优化部署脚本

---

#### 2017/10/20
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 整理文档，准备PPT

#### 2017/10/19
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 整理文档，准备PPT

#### 2017/10/18
* 部门例会
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 清理构建代码，推送到Github分支

#### 2017/10/17
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 通过环境变量解耦本地路径
    * 整理一些相关资料，用于给大家介绍

#### 2017/10/16
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 规划`All-In-One`模式的个人开发环境结构

---

#### 2017/10/13
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 集成爱板网`bbs`, `shop`, `webinar`, `Atmel-Kits`, `arm-stm32`

#### 2017/10/12
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 集成`www.eeboard.com`和`jingyan.eeboard.com`

#### 2017/10/11
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 集成`account.eefocus.com`和`ssp-client`

#### 2017/10/10
* 部门例会
    * 员工手册更新
        * 经理以上级别加班可以转成调休，需要自己保存加班单，不能折现
        * 个人可休年假的天数，根据工作的月数计算，原则上不能预休
        * 取消不戴胸卡的罚款
        * 可能的福利：茶水间会添置咖啡机
    * 提醒大家贵重物品要保管好
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 根据现有测试环境的架构，调整`sso.eefocus.com`部署脚本
* 简历筛选

#### 2017/10/09
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 构建了一个自定义PHP镜像，用于`sso.eefocus.com`

---

#### 2017/09/30
* 配合调查爱板网服务器过载问题
    * 怀疑是前几天DDOS攻击的后续攻击，没有找到CC攻击的数据证实
    * 也有可能是程序出了问题，需要配合日志调查

#### 2017/09/29
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)

#### 2017/09/28
* 切换部署阿里云高防IP
    * 通过IP变更，整理网站内部依赖IP的业务节点，并形成必要的脚本，提高未来类似操作的效率
* 部门主管例会
    * 经理以上级别加班
    * 年假
    * 胸卡
    * 福利
* 电路城改版需求讨论会
    * 少部分是PC网页Bug修复
    * 主要是移动端适配
    * 有个商家身份的新需求，后期再讨论

#### 2017/09/27
* 寻找DDOS攻击解决方案
    * 选择不多，只能试试高防IP效果
        * 需要切换IP，影响SEO
        * 有成本，可以等攻击结束后，切换回原IP
* 了解Chrome浏览器即将加大广告屏蔽力度的情况
* 面试
    * 前端x2（一位比较理想，备选）
* 关于数据平台和EDM发送平台的改进讨论
    * 定位用户来源字段
        * `eef_user_profile.registered_source`
        * `eef_user_profile.account_source`
    * login_count计数不准确
    * 希望能识别出每个网站的新用户，归到网站新用户邮件组
        * 目前与非网邮件组已经在这么操作，靠手工维护
        * 要依赖用户来源字段
    * 在sendy里筛选非活跃用户，从邮件组删除
    * 新建邮件域
        * 先建一个爱板网的域做测试，旧的效果不好，需要重做
    * 需要提供更多邮件状态数据
        * 退订、弹回、发送失败等
            * 可能需要结合postfix的日志，检查弹回和失败情况
        * 退订的情况已经可以反馈到pi系统后台
        * 失败的情况希望能反馈到pi系统后台

#### 2017/09/26
* 确认Revive Adserver(OpenX)的拦路虎广告不支持显示倒计时，需要定制开发
* 登录注册流程优化讨论

#### 2017/09/25
* 部门例会
    * 申请测试/上线的邮件规范
        * 发一封全新邮件
        * 测试收件人是QA，上线收件人是运维
        * 邮件内容简述测试/上线的主要内容，并注明**是专用邮件，非需求讨论用途**
    * 未来项目中避免使用方正等收费字体，已使用的资源设法修改
    * 内部培训
        * **瑞琴**负责把以前编排的培训计划整理到[Wiki页面](Knowledge-Sharing)
        * 每个人在[Wiki页面](Knowledge-Sharing)补充自己感兴趣的话题
* 整理技术规划

---

#### 2017/09/22
* 继续摩尔吧项目讨论
* 调研[基于ELK的日志分析系统](/eefocus/eefocus_search/wiki)
* 收到方正字体使用提示函

#### 2017/09/21
* 简历筛选
* 摩尔吧项目讨论

#### 2017/09/20
* 关于数据平台和EDM发送平台的改进讨论
    * 数据平台
        * 基于Pi系统的前后台应用
            * 一张主表保存用户的各种统计信息，一人一条记录，字段很多，部分字段已经不用了
            * 数据来源包括：EDM打开、EDM点击、页面JS追踪得到的数据等
            * 可以组装SQL查询条件，但是对于复杂的查询还是需要用phpMyAdmin处理
                * 通过后台查询的数据，还要导出来在excel中二次处理，使用并不方便
            * 推测数据是异步离线生成方式，主要靠计划任务脚本统计数据，并更新到数据库
            * Wiki上关于项目的开发文档很少，微微有部分使用文档，可供参考
                * 数据表字段结构需要重新整理，形成文档
            * 存在一些Bug，像数据不全或者统计不准确一类
        * 局域网的`stat.local.eefocus.com`可以停用，数据已经不更新了
        * 新需求
            * leads表单的部分数据能更新到数据平台
            * 能发现一些新的热词，用于更新映射关系
    * EDM发送平台
        * 购买的软件包：[[https://sendy.co/]]，不贵，大版本升级需要付费
        * 自建的网站服务，用于发送邮件
            * 需要了解具体功能，能做哪些事情
            * sendy代码可能被改动过，但是没有在github上维护
        * 还在用第三方发送服务（如sendcloud），用于注册等高质量发送任务
        * 新需求
            * 对于新增用户，希望能自动添加到对应的用户发送组
                * sendy提供了部分api，包括添加订阅者的功能，这个需求应该可以实现
            * 针对重要的网站，创建单独的邮件发送域，可能需要申请新的公网IP

#### 2017/09/19
* 电路城在七牛云的存储费用突然增加
    * 主要是流量增加引起的
    * 七八月份流量增加特别明显
    * 广东地区占比最高
    * 公司内部的访问流量和次数特别高
    * 流量占比最大的都是一些大图片，附件占比少

#### 2017/09/18
* 例会
    * GitHub仓库存在很多分支，如果能确认是已经停用的，可以删除掉
    * 平时的各种文档，注意命名格式规范，形如`文件上传规则-冯瑞琴-20170808.txt`
    * 强调几项日常流程，需要邮件申请
        * 办公设备申请 - 负责人：**卢朋**
        * 加班 - 负责人：**冯瑞琴**
        * 请假 - 负责人：**冯瑞琴**

---

#### 2017/09/14
* Code Review
    * 发送注册邮件时候的错误处理
    * 爱板网论坛头像同步
* JS代码风格讨论
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
* 面试
    * 产品经理x1（有一定设计经验，较腼腆，待定备选）

#### 2017/09/14
* 筛选简历
* 调研`meetup.com`
    * 线下聚会，线上组织
    * 偏陌生人社交
    * 多次聚会后能形成圈子
    * 核心元素有
        * 地理位置
        * 兴趣领域
        * 标签
    * 基于以上元素的推荐
    * 国内竞品
        * eventdove.com - 商业会议类，提供票务服务
        * someet.cc - 青年兴趣活动平台，基于微信服务号
        * 豆瓣同城 - 艺术类活动、聚会，提供票务服务

#### 2017/09/13
* 处理网站被恶意镜像的案例
    * 查IP，通过路由找出可能的虚拟主机托管商，投诉
    * 查域名归属，可能能查出注册人或公司的相关信息，投诉
    * 找百度投诉
* 落实域名管理问题，确保只有必要的人可以操作
    * 由**晓诗**负责管理DNSPod账号，并立刻修改当前密码
* 摩尔吧项目改版，前期做一些分析和整理
    * 功能相关的问题汇总
    * 产品和运营手段

#### 2017/09/12
* 准备思得普JD
    * 网站架构师
    * 前端工程师
    * UI设计师
* 恢复job4ee网站，了解招聘相关的功能

#### 2017/09/11
* 部门例会
    * Mouser大赛项目的报名部分较复杂，需要开发做好设计文档，用于评审和测试参考 - 刘卓
    * 发送激活邮件的功能需要强化
        * 增加异常处理，把发送失败的状态记入数据库 - 刘卓
        * 增加监控，今日发送失败数增加要报警 - 卢朋
    * leads表单功能调整，展示时候自动填充已有信息，而不是隐藏已有信息
    * D5有一个通过ftp上传pdf的操作，需要查清用途，看是否有更优方案
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)

---

#### 2017/09/07
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * GitHub仓库有很多利用分支做仓库的用例，难以平衡开发便利性和部署便利性，需要取舍或者寻求更优方案
* 电路城优化改版讨论
    * 提出了少量功能点改进，一些移动端优化意见
    * 等运营内部继续讨论改版需求，再确定改版范围和力度

#### 2017/09/06
* [开发环境优化方案调研](Development-Environment-Based-On-Docker)
    * 寻找基于Docker的实践案例做参考

#### 2017/09/05
* 分析业务部门**优化注册和登录流程**的需求
    * 现状
        * 唯一值字段
            * 账号 - identity
            * 邮箱 - email
            * 手机 - mobile_phone
            * 昵称 - name
        * 可以用账号、邮箱、手机登录
        * 邮箱在注册过程中做验证
            * 不验证有什么后果？
        * 手机在注册后单独验证绑定
            * 可以解除绑定
        * 可通过邮箱和手机两种方式找回密码
        * 可通过微博、QQ登录
            * 登录授权后，会要求绑定与非账号
            * 没有找到管理绑定关系的入口
    * 优化需求
        * 期望
            * 简化注册流程
            * 手机比邮箱可以更快捷激活账号
            * 拓展一种触达用户的渠道，现有EDM方式效果下降
            * 把注册表单和商业表单的内容能打通，注册到商业的单向打通容易操作，反向会有有效性问题
            * 是否注册时候可以同时填写商业表单
        * 集成微信登录
            * 可能需要注册与非网公众号
        * 取消邮箱和手机注册的页面切换，合并到一个页面，要求必填手机号和邮箱
        * 注册激活通过手机短信方式，邮箱激活放在注册后另行诱导
        * 注册页面不需要填写昵称
            * 默认昵称和用户名一样
            * 如果和已存在昵称冲突，加随机后缀
            * 保证昵称是可以修改的
* 开发环境优化方案调研

#### 2017/09/04
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 合并`primary-donglijun`分支到`primary`，并上线新版本
* 部门例会
    * 公积金计算规则变化
    * 婚假
        * 劳动局规定半年内休完婚假
        * 最多只能分两次休完
    * 婚、丧、产、哺乳假等必须发生在公司劳动合同期间内
    * 年假提前透支不能超过全年假期的30%
    * 自带办公电脑的补助可能会取消，3年到期的人也可以申请台式办公电脑

---

#### 2017/09/01
* UI新同事入职
    * 开通必要权限
    * 介绍工作环境和规范
* 讨论项目进度
    * 商业项目 - 近期两个都卡在UI设计阶段，一直在修改，没能定稿
    * 摩尔吧GA事件跟踪埋点 - 确认GA后台展示效果能满足需求
    * 小脚丫网站 - 缺少产品设计和主导

#### 2017/08/31
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * [性能分析](PHP-Performance-Profiling)
* 运维工作讨论
    * 低访问频次虚拟机可以把部分CPU核心调剂给性能需求高的网站`eefocus`、`eeboard`
    * 排查NFS的磁盘占用情况
        * session - 可能的话，各程序迁移到`Redis`
        * cache - 可能的话，各程序迁移到`Memcache`
        * assets - 各种用户上传的附件、图片，不能动
        * d5
            * pdf - 用户下载内容，不能动
            * html预览内容 - 已经不在用了，打包备份，移走
        * backup - 近期的保留，时间久的也移走
            * 办公室内部可以保存一份
            * 阿里云文件存储可以保存一份
    * 在阿里云搭建一套测试环境，解决本地环境性能低下无法做压力测试的问题
        * 需要购买`ECS`和`RDS`，保证性能匹配生产环境的实例
        * 优先部署主站文章和爱板网的环境
    * 搭建环境测试程序升级到PHP7的兼容性
        * 测试`extension`的兼容性
        * 测试代码的兼容性
        * 优先测试主站文章和爱板网

#### 2017/08/30
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 合并`article-donglijun`分支到`aritcle`，并上线新版本
    * [性能分析](PHP-Performance-Profiling)
    * 额外增加了一个虚拟机实例，压测表明处理能力提升
* 周六爱板网无法访问事故跟踪分析
    * 完成[阶段性报告](2017-08-26-爱板网无法访问)
* 部门主管例会
    * 近期人员变动情况
    * 个人公积金变化
    * 员工手册即将调整部分内容
    * 员工离职，需要交接各种账号
    * 整理废弃掉的社区

#### 2017/08/29
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **美琴**开始`article`代码的功能测试，测试完先上线；`primary`代码后测，第二批次上线
* 周六爱板网无法访问事故跟踪分析
* 例会
    * 确定工位调整方案
        * 依照公平公正公开的基本原则
        * 提高整体效率为目的
        * 照顾大多数人的意愿
* 和三位实习同学讨论确定未来工作安排

#### 2017/08/28
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 压测增加缓存支持的代码，发现整体性能提升不明显，数据库已经没有慢查询，瓶颈转移到Web服务器处理能力
        * **可以通过增加Web实例扩容，达到了阶段性结果**
        * **下一步的工作是尝试优化程序性能**
* 周六爱板网无法访问事故跟踪分析
    * 讨论事故当天的处理过程，及下一步的排查思路
    * **晓诗**和**卢朋**合作整理事故报告，**管中**、**星宇**、**刘卓**配合排查代码和数据库结构
    * **晓诗**负责优化阿里云报警检测机制，支持检测页面内容
    * **刘卓**负责规范爱板网管理员账号
        * **一个账号，一个密码，杜绝共享账号，杜绝同一个密码**
        * **保证密码复杂度，杜绝简单密码**

---

#### 2017/08/25
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 分析多页面压测结果，查找是否有新的性能瓶颈点
        * 发现仍然有大量区块未设置缓存，跟**高扬**商量确认，把所有无缓存的区块统一设置`5min`缓存，晚上继续压测
            * 压测结果仍然没有改善，原来的慢查询还在，说明问题点没有找到，需要在测试环境继续分析查找
    * 继续优化`primary`分支的文章代码，已完成`activity`, `tag`, `forum`, `extendres`区块的缓存支持

#### 2017/08/24
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 发现`engine.eefocus.com/admin`后台也有部分区块没有设置缓存，已协同**高扬**处理
    * 优化`primary`分支的文章代码，已完成`article`和`blog`区块的缓存支持
* 文档整理
    * 主要是与非北京时期的工作文档，包括开发、运维、设计、测试、项目管理等

#### 2017/08/23
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 发现文章的管理后台有两个：`engine.eefocus.com/admin`，`main.eefocus.com/admin`，前者的区块都有`30min`的缓存时间，后者的区块都没有用缓存，有很大的性能瓶颈
    * 和**高扬**商量后，她根据业务需要来重新设置区块缓存，然后再压力测试观察效果
* 运维工作讨论
    * 用户行为记录
        * Web日志，当前缺少用户身份信息，网站多域名多程序多，没有简便的体现用户身份的点，需要调研其他网站的成功方案（**晓诗**）
        * JS追踪，**星宇**提示已经做过一些工作，已经在一些页面有埋点调用，需要定位代码仓库和已实现的功能，可以作为当前考虑的方案（**星宇**）
    * 全站HTTPS解决方案
        * 重点考察https://letsencrypt.org/ ，解决证书申请和更新的运维自动化（**晓诗** **卢朋**）
    * 与非搜索
        * 基于阿里云的OpenSearch解决方案，对于全文检索效果不错
        * 需要调研更细致的功能，比如是否可以替代实现datasheet5网站的需求（**晓诗**）
* 和实习同学们的工作讨论
    * 大家希望有一定难度和挑战的工作内容，目标是产生课题报告
    * 具体的方向先回去考虑，再讨论

#### 2017/08/22
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **为标签相关的区块添加缓存支持**
    * 安排**美琴**、**晓诗**在半夜流量低谷时候，压力测试主站新闻页，了解性能极限
* 例会
    * **重申根据个人需求申请办公设备的流程**
    * 讨论确定工位调整的基本方案
        * **UI设计坐一起（3位）**
        * **前端开发坐一起（3位），在UI对面**
        * **测试在UI设计旁边（3位）**
        * **项目管理靠近测试（1位），在前端旁边**
        * **后端开发和运维无特别要求，灵活调剂**
* 简历筛选
    * **发约两位PHP工程师**
* 摩尔吧改版升级讨论会

#### 2017/08/21
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **修改了两个区块类文件中的逻辑代码，添加了缓存支持，需要经过功能和压力测试再上线**
* ~~例会（推迟）~~
* 简历筛选

---

#### 2017/08/18
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **已完成4个点的定位和分析，包含部分优化前后的测试数据**
    * **确定了基本的优化策略**

#### 2017/08/17
* 和老板讨论未来的产品改进计划
    * **考虑如何打通多款产品之间的数据**
* 跟进[2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **根据`EXPLAIN`命令观察SQL语句的索引效果，尝试调整，更多细节需要搜索解决**
* 整理发送[[2017/08/12 所有网站无法访问事故 | Accident-Reports#20170812-%E6%89%80%E6%9C%89%E7%BD%91%E7%AB%99%E6%97%A0%E6%B3%95%E8%AE%BF%E9%97%AE%E4%BA%8B%E6%95%85]]的通报邮件

#### 2017/08/16
* 部门例会
    * 近期工作进展互相介绍
    * 确定工作日报记录在wiki，从下周一开始执行
        * **卢朋**用Python实现抓取每周日报内容并形成聚合页的工具
        * 建议实习同学实现用Javascript抓取每周日报内容并形成聚合页的工具，作为练习项目
    * 宣布办公设备申领规格和流程
        * 个人可根据需要申请第二台显示器，给**卢朋**发邮件，抄送**董利军**
    * 针对8.12网站事故做内部总结
* 继续[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * 安排**美琴**使用`ab`工具，做文章详情页的压力测试
* 和**瑞琴**过一遍[Ti Download Minisite](/eefocus/deploy/wiki/TI-Download-Minisite)项目文档
    * 确保需求文档阐述清楚无歧义
    * 细化[Projects](/eefocus/deploy/projects/1)中的任务分配
* 面试UI设计师（项目经验较丰富，对产品设计也有兴趣）

#### 2017/08/15
* 完善[[2017/08/12 所有网站无法访问事故 | Accident-Reports#20170812-%E6%89%80%E6%9C%89%E7%BD%91%E7%AB%99%E6%97%A0%E6%B3%95%E8%AE%BF%E9%97%AE%E4%BA%8B%E6%95%85]]
    * 增加简约版处理过程，用于邮件通报
* 跟进[2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)
* 考虑[主站文章详情页性能优化](/eefocus/deploy/wiki/Article-Module-Performance-Optimization)
    * **确定一处SQL优化方案**
* 讨论**2017 Mouser大赛**项目需求

#### 2017/08/14
* 对8.12网站无法访问事故做技术分析和改进方案
    * **形成事故报告[[2017/08/12 所有网站无法访问事故 | Accident-Reports#20170812-%E6%89%80%E6%9C%89%E7%BD%91%E7%AB%99%E6%97%A0%E6%B3%95%E8%AE%BF%E9%97%AE%E4%BA%8B%E6%95%85]]**

---

#### 2017/08/11
* 安排Wiki文档整理工作
    * 开发
        * **星宇**和**刘卓**把自己负责维护的项目列表在**[[Documenting Plan]]**，自己选择项目开始逐步迁移、完善开发文档
        * 当前进行中的项目，要直接形成开发文档，不产生新欠账
    * 运维
        * 直接参与文档完善和信息架构调整
* 跟进[2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)
* 跟**微微**、**红云**、**瑞琴**讨论近期商业项目规划
    * __了解到已经排期的有11个商业项目，根据工作量预估和优先级情况，初步确定可以在预期的时间范围内完成__
* 参加**摩尔吧设计方案汇报会议**

#### 2017/08/10
* 规划Wiki结构
    * 创建例会记录页面[[Weekly-Meetings]]
    * 创建文档整理和补充规划页面[[Documenting-Plan]]
* ~~安排Wiki文档整理工作（没来得及安排，推迟）~~
    * 开发
    * 运维
* 跟进[2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)
    * 确认需求变动，更新需求文档
* 参与**TI下载专题站**的需求讨论和确认
    * 设计和开发分别由**赵贵**、**吕怀舒**、**刘卓**负责
    * 主要程序功能基于已有的NXP Minisite代码实现
    * 增加初始数据导入和URL短链接化的功能

#### 2017/08/09
* 部门例会
    * 介绍近期工作进展
    * 日常开会的目的、原则和建议
    * 明确日常工作任务安排的规范和流程
    * 强调每个人的主动沟通能力和自测习惯
    * 一些使用GitHub的规范

#### 2017/08/08
* 参与[2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)，试行新的项目流程
    * __整理完善需求，形成产品需求文档__
    * __切分任务并转化成Issues，尝试通过[GitHub Projects](/eefocus/eeboard/projects/1)的Kanban管理项目进度__
* 筛选简历

#### 2017/08/07
* ~~部门例会（时间不足，延期）~~
* 2017 Mouser线下研讨会深圳站讨论
    * __根据已知的需求，讨论确认可能存在歧义的功能点，并估算项目工期__
    * __构建项目Wiki页面 [2017 Mouser线下研讨会](/eefocus/eeboard/wiki/Event-Mouser-Seminar-2017)__
* 前端新同事入职
    * __介绍工作环境，协商确认上手的工作任务为2017 Mouser线下研讨会深圳站页面制作__
    * __构建技术部新成员[入职指南](../Getting-Started-Guide)页面__
* 面试
    * __产品经理x1（思路比较清晰，语速快吞字容易听不清，待定备选）__

---

#### 2017/08/04
* 面试
    * __产品经理x1（有一定的运营经验，但是表达能力不足，思路不是很清晰，暂不考虑）__
* 测试组讨论GitHub Issues使用
    * __演示了GitHub Projects功能，考虑作为未来项目管理的辅助工具__
* 和高扬、微微讨论项目流程规范
    * __一致同意项目开发按照统一标准排期，特殊情况需要插队的，需要部门负责人同意，并邮件抄送高扬、徐微微、董利军，如果是老板指派的项目要额外抄送苏公雨__
    * __避免业务需求直接找开发和设计人员的情况，一定要走正式邮件并抄送冯瑞琴，以后的开发任务统一体现成GitHub Issues，分配到具体人完成__

#### 2017/08/03
* ~~测试组讨论GitHub Issues使用，确定下第一版模板（测试组开会，没来得及，改明天）~~
* 验收老胡的交接文档
    * __星宇确认够用__
    * __运维方面确认不需要交接__
* 面试
    * __产品经理x1（对产品工作有一些个性的见解，待定备选）__
* 办公室固定资产规范管理（主要是电脑主机和显示器）
    * __卢朋负责把当前资产分配信息编号并整理到Wiki__
    * __以后申请主机或者显示器，需要通过正式邮件提出，并更新到资产列表__
    * __不允许私自取用资产设备__
* 个人工作用电脑碰到问题，需要花费长时间解决的情况，也需要规范
    * __通过正式邮件申请协助，抄送相关部门负责人和赵姝__

#### 2017/08/02
* 面试
    * __上午产品经理x1（待定备选）__
    * ~~下午高级PHP开发x1（对方取消）~~
* 考虑用例模板设计
    * 和预想的有差异，大概分展示类和功能类用例，考虑到想把用例作为任务指派给开发人员，那就要前端、后端用例分开写，可能会增加书写负担
    * 作为任务的用例，往往不需要特别详尽的步骤描述
* 讨论老胡工作交接进展
    * __创建了一个[[文档索引页 | Members-huyouzhang]]，作为交接文档的汇总入口__

#### 2017/08/01
* 筛选简历
    * __挑选出了一份美术设计+前端的候选面试__
* 拟测试组讨论GitHub Issues使用
    * __在当前提Bug流程中，练习使用规范的Markdown语法__
    * __美琴尝试整理一个Bug的Issues模板__
    * __我根据现有的Excel用例列表，尝试整理一个用例的Issues模板__

#### 2017/07/31
* 筛选招聘简历
    * 预计69份，__筛选出8份联系面试__
* 了解近期工作进展
    * 前端工作量仍然很大，月中才能有充足人手分担任务
* 参加运营部门例会，了解业务状况和存在的问题
    * 由于管中负责bom2buy开发，cirmall缺少专门的开发负责人
        * __已跟管中确认，cirmall累计的需求已经开发完成，进入测试阶段；3位实习同事已经上手，可以逐步接手cirmall维护开发__
    * 爱板网内容百度不收录，原因还未确认，很可能跟7月初网站频繁500错误有关
        * __凸显缺少专门研究SEO优化的人才__
    * 爱板商城需要增加微信支付渠道
        * __袁倩提供有支付资格的微信号，瑞琴已安排星宇研究集成方案__