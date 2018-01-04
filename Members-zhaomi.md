**[>返回成员列表](Members)**

#### 搁置问题，优先商业项目
    
    * cirmall移动端穿插着做，每天分配3小时给cirmal


#### 2018/01/04

* 线上发现一些样式问题    6h
  * 1，爱板经验通过测试又发现一些隐藏的问题，例如详情页滚动到顶部被遮盖/分类页和tags页右侧热门活动的问题/
  * 2，爱板资讯部分的tag 标签有溢出的问题，已修改，
       * 这个是最早需求提的时候曾经说会自己控制标签的长度和个数，保证只有一行，且不会超过~ 然并卵，现在有两种方案
       * 1，一种方案是给标签限定长度，试了一下，很多正常长度的标签都会被隐藏部分，应该不太符合需求，所以不采取；
       * 2，现在只能改成换行的方式来展示了
  * 3，cirmall移动端错乱，需要微调到不至于太难看的样子，主要是广告部分以及底部的问题，采用了隐藏广告位的方式，目前还存在很多样式不合理的地方，但是都是布局问题，目前没有解决方案，等cirmall移动端制作提上日程在做打算

* stepFPGA    1h
  * 设计师提供了设计图，页面微调



#### 2018/01/03

* 爱板经验线上发现一些样式问题    2h
  * user下的热门活动样式错误，发现是和最近修改的样式冲突，已解决
* 例会  0.5h
* stepFPGA小脚丫       4.5h
  * 参照word里提出的问题进行修改调整
  * 小脚丫问题整理，问题整理后基本没什么异议，遗留第10点等待设计师给出图片替换调整。


#### 2018/01/02

* 小脚丫遗留交互优化以及bug开始    4h
  * 遗留交互优化（弹出下拉窗的定位问题优化）
  * word文档里提出的问题

* 刘雷组织的cirmall小分队会议，主要讲cirmall改版中需要用到的新技术和环境配置等问题  3h


***
***

#### 2017/12/29
* 检查爱板升级后问题      2h
 *  升级后本地启动后，爱板新修改的资料详情页无法进入，后咨询星宇和卢朋后获知，需要修改本地的文件配置文件
    `` rewrite ^/download-detail/(zip|pdf)-([^/]+)$ /wp-content/plugins/download-monitor/download_detail.php?id=$2.$1 last;
     rewrite ^/download-detail/([^/]+)$ /wp-content/plugins/download-monitor/download_detail.php?id=$1 last; ``
* 使用brew install安装了一下 iterm2/Beyond Compare/oh-my-zsh/solarized       3h
  * brew 使用方式练习了一下  brew search（搜索） brew list  已安装软件  

* 添加整理了一些对工作有帮助的网页   2h



#### 2017/12/28
* 毕业设计修改bug（已经上线）      4.5h
* 网站升级分享                   1h
* 整理收藏网站                   1.5h



#### 2017/12/27
* 毕业设计修改bug      4h
* eeboard 升级后的样式问题修改   1.5h
* 协助雪媛修改nxp EDM   1h


#### 2017/12/26
* 毕业设计      5.5h
  * 已提交测试，目前还需要运营提供一些资源即可
* eeboard 升级后的样式问题修改   1.5h



#### 2017/12/25

* 毕业设计    7h

***

#### 2017/12/22

* 毕业设计    7h



#### 2017/12/21 

* 毕业设计开始     5h
* 生日会          1h
* 分享交流        1h

#### 2017/12/20 

* 安装配置docker             3h
  * docker 启动成功，爱板本地数据库导入调试
  * 学习 使用docker本地调试eeboard 
    * 从git切换需要调试的分支 （master-zhaomi from master-donglijun）,修改deploy-local-wordpress.sh 文件后的对应分支后跑 www-eeboard-com/deploy-local-wordpress.sh命令即可，
    * 升级wordpress需提前禁用插件，按步骤升级
* 毕业设计开始    4h


#### 2017/12/19 
* 关于毕业设计的小型需求会议    1h
* 安装配置docker             6h
  * 遇到问题，search启动正常，eeboard启动不正常，服务器一直起不起啦，报504的错,中间有一次eeboard会跳转到sso,目前还没有解决

#### 2017/12/18 
* 高通的定制模板   测试移动端样式微调（已上线）    4h
* 例会  1.5h
* cirmall修改QQ   0.5
* 凌力尔特文字修改【基本都在后台修改，我修改了主站导航在后台设置】  0.5

***

#### 2017/12/15 
* 高通的定制模板调整加申请测试    7h
  * 遇到一个小问题，moore8头部尾调用的问题，后来星宇解决了
  * 测试同学提出一个疑问，即报名后页面时候也要做出高通定制化的（本来报名后的模板和报名前使用的不同模板，页面样式也不同，如果需要定制还需重新设计规划页面内容以及调用），目前等到客户回复中
 

#### 2017/12/14 
* 高通的定制模板开始调整详情页。 7h
  * 分支是master-series,模板新加在view/custom  下 course_view_{id}，此处为重写模板，即有模板的调用此处的模板，没有的就调用默认的模板，模仿的是录播course_view文件，右侧下面静态的加了两个高通的模块
  * 首先需要创建高通课程对应的课程，获得课程ID，然后在custom 下添加对应id的重写模板。
  * 询问查看雪媛的聚合页进度，已经完成了pc端的切图，预计明天上午可以完成适配，下去测试
  

#### 2017/12/13 
* eeboard 爱板5周年庆  5.5h
  * 上线后有一个大的逻辑变动，即秒杀表单不在活动填，到商城去填，页面只要登陆后取是否填表单的值，展示秒杀状态

* 高通的定制模板开始调整详情页。 1.5

#### 2017/12/12 
* eeboard 爱板5周年庆上线后调整   5.5h
  * 上线后运营提出要添加等待秒杀的状态，即用户登录后，需要知道当前秒杀卡板是否完成预约，如果预约了则展示等待秒杀，星宇又加了一个接口。

* 例会  1.5h

#### 2017/12/11 
* eeboard 爱板5周年庆调整+测试   7h
  * 这次的主要任务点是解bug,以及增加运营后续提供的卡板资料

***

#### 2017/12/10  加班
* eeboard 爱板5周年庆切图+逻辑调整 9h
 * 这次的主要任务点是整理卡板资料，对照文案，以及调试接口。期间有几个接口还没有调通，需要周一来了请后端同事再看一下。

#### 2017/12/8
* eeboard 爱板5周年庆切图+逻辑调整 7h

#### 2017/12/7
* eeboard 周年庆开始切图 7h

#### 2017/12/6
* eeboard 周年庆开始切图 7h


#### 2017/12/5
* 贝能二期辅助雪媛 2h
* 爱板bbs主页修改需求 3.5h 
* 例会   1.5h

#### 2017/12/4

* 请假一天

***

#### 2017/12/1

*  贝能二期（给雪媛讲解和建活动模板）    4h
*  爱板周年庆活动会议                 3h

#### 2017/11/30

*  部署docker     7h

#### 2017/11/29

*  cirmal 移动端     7h



#### 2017/11/28

*  贝能项目上线后修改      0.5h
*  爱板下载资料频道遗留问题修改/活动筛选样式丢失问题 (已上线)   3.5h
*  例会        1.5h
*  cirmal 移动端     1.5




#### 2017/11/27

* 贝能项目    【100%】        3h
  * 移动端bug微调与上线                  
  * 上线后运营提出的文案修改以及细节调整    
*  爱板bbs主页banner和广告后台的需求修改   3h
*  爱板下载资料频道遗留问题修改 【50%】    1h

***
#### 2017/11/24

* 贝能项目    【100%】        7h
  * 状态：pc+移动端已 提交测试，bug95%修改完，还有个别地方需要和设计确认，预计周一上午上线 
  - 静态切图 3             【50%】
  - 数据调用与调整         【30%】
  - 移动端适配            【20%】

#### 2017/11/23

* 贝能项目     【80%】        7h
  - 静态切图 3             【50%】
  - 数据调用与调整         【30%】
  - 移动端适配            【20%】

#### 2017/11/22

* 贝能项目     【50%】        7h
  - 静态切图 3             【50%】
  - 数据调用与调整         【30%】
  - 移动端适配            【20%】

#### 2017/11/21

* 帮助雪媛排查爱板缓存问题     1h
* 贝能项目     【30%】        6h
  - 静态切图 3             【50%】
  - 数据调用与调整         【30%】
  - 移动端适配            【20%】




#### 2017/11/20

* stepFpga页面优化  【100%】 4h 
  - 还有最后的细节交互优化问题：1，优化弹出窗口的位置；2，关闭弹出框口的功能需要点击空白处关闭。
* 例会 1.5h
* 帮助雪媛认识爱板   0.5
* 开始贝能项目       1
  

***

#### 2017/11/17

* stepFpga页面修改  【95%】 6.5h  
  - 还有最后的细节交互优化问题：1，优化弹出窗口的位置；2，关闭弹出框口的功能需要点击空白处关闭。
  - 芯片选择，点击左侧芯片弹出选择窗口，点击右侧筛选弹出选择窗口已完成
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】


#### 2017/11/16

* d5需要用极速模式打开，查找了一下原因，提交了一下 ，已解决  【100%】0.5h
* stepFpga页面修改  【85%】 6.5h
  - 【备注】：芯片选择，之前了解需求的时候没有了解清楚，这个还需要再做一下选择高亮的交互，预计一天
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】


#### 2017/11/15

* stepFpga页面修改  【65%】 7h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】
 

#### 2017/11/14

* stepFpga页面修改  【55%】 2h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

* 例会  1.5h
* cirmall会议  2h


#### 2017/11/13

* stepFpga页面修改  【50%】 7h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

***
#### 2017/11/10

* stepFpga页面修改  【30%】 7h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】


#### 2017/11/09

* stepFpga页面修改  【20%】 3.5h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

* 爱板资料下载--bug修复  （第二批bug已经修改完）等待验证和确认【90%】 3h


#### 2017/11/08

* stepFpga页面修改  【10%】 1.5h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

* 爱板资料下载--bug修复  （第一批bug已经修改完，等待测试继续测试结果）【60%】 3.5h
* 爱板bbs线上bug修改         【100%】 2h



#### 2017/11/07

* stepFpga页面修改  【8%】 0.5h
  - [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

* 爱板资料下载--bug修复 【2%】 1h
* 爱板bbs线上bug修改          1h
* 例会   1.5h
* cirmall移动端改版会议       3h

#### 2017/11/06

* stepFpga页面修改  【7%】 3.5h
  -  [原有样式bug修复](https://github.com/eefocus/stepfpga/issues/7)            整个修改所占比重【10%】 
  - 管脚分配--internal  已存在部分，需要修改优化右侧的选择部分的就是               整个修改所占比重【40%】  
  - 管脚分配--external  完全没有的页面，要重新构建选择高亮效果                    整个修改所占比重【50%】

* 爱板资料下载--最后数据调以及更新到测试环境 【100%】 3.5h


***

#### 2017/11/3
* 爱板下载资料 【98%】  6h
  * 新筛选修改 开发环境的筛选部分已完成          3/10 【100%】
  * 资料详情页页面优化(页面数据调用已完成)       1/10 【100%】 
  * 资料筛选页面（数据调用调整）                6/10  【100%】  1.5h
  * 页面逻辑自测与bug以及细节调整，已和设计确认并优化细节(包括资料频道表格的样式优化)   【100%】 4h
  * [爱板资料搜索页提交](https://github.com/eefocus/eeboard/commit/0d81d749ab6ea9699b357e77ec486fbc97f55725)

  * (新需求)附件下载部分根据实际情况是没有筛选分类的，但是运营提出即使暂时第一期没有分类也需要在左侧添加时间、热度、标题搜索等筛选，详情见邮件新需求。                          预计半天左右，下周一星宇提供数据后即可完成  1h

* fpga 小脚丫的需求了解   1h
 


#### 2017/11/2
* 爱板下载资料 【95%】  6.5h
  * 新筛选修改 开发环境的筛选部分已完成          3/10 【100%】
  * 资料详情页页面优化(页面数据调用已完成)       1/10 【100%】 
  * 资料筛选页面（数据调用调整）                6/10  【95%】


#### 2017/11/1
* 爱板下载资料 已完成【85%】  5h
  * --  新筛选修改 开发环境的筛选部分已完成      3/10 【100%】
  * 资料详情页页面优化(页面数据调用已完成)       1/10 【100%】 
  * 资料筛选页面（搜索页页面样式修改与数据调用） 6/10  【70%】
* 例会  2h

#### 2017/10/31
* 爱板论坛主页已上线      3.5h       
  * 上线后有一些未出现的情况修改调整      【100%】
  * (新功能需求)爱板导航下面要加自己的广告推送，需要在上传幻灯片的地方添加一下上传。【100%】

* 爱板下载资料 已完成【70%】  3.5h
  * --  新筛选修改 开发环境的筛选部分已完成      3/10 【100%】
  * 资料详情页页面优化(页面数据调用已完成)       1/10 【100%】 
  * 资料筛选页面（头部优化调整）                6/10  【50%】


#### 2017/10/30
* 爱板论坛主页bug修改以及广告调整添加           【100%】 2.5h
  * (新需求)爱板论坛所有的导航都要统一修改      【100%】  2.5h
  * (新功能需求)爱板导航下面要加自己的广告推送，需要在上传幻灯片的地方添加一下上传。

* 爱板下载资料 已完成【60%】  3h
  * --  新筛选修改 开发环境的筛选部分已完成      3/10 【100%】
  * 资料详情页页面优化(页面数据调用已完成)       1/10 【100%】 
  * 资料筛选页面（头部优化调整）                6/10  【10%】


***

#### 2017/10/27
* 爱板论坛主页bug修改                        【90%】 3h
  * (新需求)爱板论坛所有的导航都要统一修改      【50%】 1.5h
* 爱板下载资料 【45%】2.5h  
  * --  新筛选修改 开发环境的筛选部分已完成    3/10 【100%】
  * 资料详情页页面优化(还差页面数据调用)       1/10 【70%】    
  * 资料筛选页面                             6/10  【0%】

#### 2017/10/26
* 爱板论坛主页bug修改                        【70%】 2h
* 爱板下载资料 【37%】 3.5h
  * --  新筛选修改 开发环境的筛选部分已完成    3/10 【100%】
  * 资料详情页页面优化                        1/10 【45%】  
  * 资料筛选页面                             6/10  【0%】



#### 2017/10/25
* 爱板下载资料 【32%】 4.5h
  * --  新筛选修改 开发环境的筛选部分已完成    3/10 【100%】 1h
  * 资料详情页页面优化                        1/10 【20%】   3.5h
  * 资料筛选页面                             6/10  【0%】
* 爱板论坛主页bug修改                        【10%】 1h
 * 爱板测试环境不知道为什么，登录后就提示连接不到，导致测试无法进行，卢朋查找修复了很久也不知道什么原因


#### 2017/10/24
* 爱板bbs主页 -- 社区活动   已提交到测试环境 【95%】4.5h
  * bbs 分支是eeboard-bbs-mi      eeboard  分支是eeboard-mouser201708
* 学习docker      2h

#### 2017/10/23
* 爱板资料下载 -- 新筛选修改 【95%】5h
* edm修改      【100%】2h

***

#### 2017/10/20
* 爱板资料下载--新筛选修改 【45%】1h
* 爱板论坛主页---首页幻灯片调用【100%】3h
  * 直接使用后台的获取列表的接口，按需求展示在主页。
* 爱板论坛主页---新导航添加版块列表 【60%】3h
  * 主页本身有侧导航，现在顶部导航也要添加相同的版块导航，虽然很重复，但是跟运营提出后，仍然需要添加。但是由于本身的主导航是一个固定的模块且很多地方都在使用，所以要使用js动态插入的方式给首页加这个版块

#### 2017/10/19

* 爱板资料下载--新筛选修改  【40%】3h
  * 样式优化继续进行中，正好和论坛后台穿插着做。
* 爱板论坛主页---后台可视化上传--接口调用与调试 【70%】4h 
  * 目前还差在论坛主页展示出来。图片上传功能是在点击图片后直接上传并范回图片链接，展示到对应位置。目前这个功能的流程是，只有管理员可进入这个链接，进入页面后，首先调用存在的幻灯片的数据，并展示出来。文字提示了图片上传的大小，要求是400*300，并且每次提交可以增加一个新图片选项，统一提交。

#### 2017/10/18
* [分享插件对比](https://github.com/eefocus/DevOps/wiki/%E4%B8%89%E4%B8%AA%E5%88%86%E4%BA%AB%E6%8F%92%E4%BB%B6%E5%AF%B9%E6%AF%94)   【100%】1h
* 例会  2h
* 爱板资料下载--新筛选修改  【20%】3h
  * 下载资料页顶部的筛选，除了资料页使用到之外，还包括搜索结果页、评测文章、评测文章结果页，涉及到的模板修改有6个，此外，新设计稿改变了默认的多选框样式，需要通过js的方式重新添加模块，优化原本的样式，所以比较费时间


#### 2017/10/17
* 论坛首页改版--可视化上传后台【50%】4h
  * 前台的数据模拟展示、模拟提交、多图片上传和预览功能已经完成，目前需要后端提供图片上传的接口和提交的接口，刘卓现在手上有别的事情，所以这个暂时搁浅
  * [bbs后台上传](http://www.eeboard.com/slider-bbs/)   模板文件  \\192.168.0.60\public\www.eeboard.com\wordpress\wp-content\themes\eeboard\activity\bbs-index-slider.php   链接在后台配置
* leads表单有个小bug,已修复   0.5h
* 提交之前整理的总结到github上
  * [表单创建流程须知](https://github.com/eefocus/deploy/wiki/Leads表单创建流程2)
 


#### 2017/10/16
* 请假一天

****

#### 2017/10/13
* 论坛首页改版--可视化上传后台
  * 现在使用的方式是，在爱板新建了一个上传模板，专门上传bbs首页的轮播切换



#### 2017/10/12
* 爱板论坛新版修改 【30%】3.5
 * 由于数据刚刚恢复，有些模块还需调整，之前做的，部分文件图片丢失，重新切图片，调整，目前，除幻灯片和社区活动之外，基本都恢复了。
 * 由于幻灯片需求提出要后台自定义添加修改，和刘卓商量，有两种方案，一直调主站的后台模块，一种是自己另外写
* 下午有事请假3小时


#### 2017/10/11

*  leads模板添加过短表单时告知书的显示方式 ，已上线 【100%】1.5h
```
   // 过短的表单
    var thisFromH = $( '.survey-form-iframe' ).height();
    var docHeight = $( document ).height();
    if( thisFromH < docHeight ){
      if( docWidth>320 ){
        $('#noticeArea').css({
          'top': '10%',
          'bottom': '5%',
        });
        $('.survey-form-iframe,.survey-custom-scrollbar,.mCustomScrollBox,.mCSB_container').css({
          'height':'550px',
        });
      } else {
        $('#noticeArea').css({
          'top': '8%',
          'bottom': '0',
        });
        $('.survey-form-iframe,.survey-custom-scrollbar,.mCustomScrollBox,.mCSB_container').css({
          'height':'500px',
        });
      } 
    }
```
  * 对比 jiathis,bshare,bdshare三个，整理了一个ppt,暂时放在了前端讨论组里，等待讨论  3.5
    * jiathis官网目前已经恢复，额，但是惊弓之鸟的我们现在都不敢用了。这个插件是之前的前辈推荐的，轻量级，快速，简单。对于微信分享，目前微信的规则已经改变，不认证微信公众号的分享的文章本身就不会带图片和描述，还有加后缀?###这样的链接不能分享出图片来的原因是：在微信链接处理上，可能需要做一些处理（星宇说的）


#### 2017/10/10
  * 硬来分享插件替换成 bshare【100%】4h
   * 本来使用的是口碑一直很好的Jiathis,但是Jiathis官网十一长假的时候忽然挂掉了，知乎上说百度分享bdshare貌似和angularjs还有一些冲突，buzzinate 公司 的bshare目前市场占有率也是很高的 --“分享按钮涵盖23万家网站，日均覆盖PV高达16亿”，所以选用了bshare
   * 百度分享对搜索排名其实没有所谓的优化，我们收到很多站长的反馈，添加百度分享后排名并未提升，收录量有时甚至会降低。搜索是核心业务，如果仅仅因为一个添加一个按钮就影响排名，那百度搜索将会充斥着垃圾站，百度利润90%来自搜索，李彦宏不会那么笨去冒这个险。-----摘自知乎
  * 例会 2h
  * 资料下载，开始了一点点，有紧急的事处理又被打断了


#### 2017/10/09
  * 主站表单创建流程文档压缩包，已上传到企业网盘的技术部/前端/eefocus  文件夹下，包括刘卓写的专业的pdf和我写的非专业的pdf文档以及各个模板生成的图片预览。【100%】3h
  * 上线爱板经验频道  【100%】 1h
  * 解决yl移动端不能展示leads表单的问题，原因是之前没有添加统计的一个插件，中间还发现有的测试表单无法提交，询问刘卓之后，他说无意中发现如果不勾选email选项的话就会提交不了（这个问题暂不做处理），已上线，上线后要求活动http://www.moore8.com/yl/event/4085 可以在移动端正常填写。 【100%】3h

****

#### 2017/09/30
  * 主站表单模板用户告知书样式影响修改，目前发现由于表单的内容不同，会有很多情况测试不到，后期可能还会有一些考虑不到的情况出现，和测试协商，准备根据活动再细测 【90%】4h
  * 爱板经验优化需求修改，更新到测试环境，等待测试 【90%】2.5h
  * 主站表单须知word文档书写【50%】0.5h

#### 2017/09/29
  * 主站增加广告位，手机端被屏蔽的问题，寻找原因和解决办法，无果； 4h
    * 屏蔽原因大致是由于opneX插件内部的一些关键词包含了类似“gaugngao、ad、pagead、show_ads.js、ads.php、ad.js、gg.js”等 ~无奈~
  * 主站表单在爱板bbs，公告部分过长则无法显示全的问题，针对线上表单226暂时解决了，等待测试后上线；【90%】2.5
    * 但是考虑到有的表单内容很少的情况下，告知书又过长的话，每个表单模板需要都添加一个最小高度，此外还有移动端的时候，表单也需要做一些对应的修改~比如，告知书的展示问题，是为了尽可能展示全，应该把width/height都设成100%这个需要抽空再改统一改一下了
 

#### 2017/09/28
   * 主站广告位上线，但是有一个问题，安卓手机浏览器过滤掉广告，这个问题暂时没有办法解决，猜测可能是新发的广告中含有gg,ad,等敏感字眼  3h
   * 爱板经验轮播插件调试上线   【100%】3.5h
   * 爱板资料下载着手开始做     0.5h

#### 2017/09/27
   * 主站移动端广告位提交测试，bug修复，提交github,等待运营那边准备好广告后上线 【100%】3
     * https://github.com/eefocus/deploy/commits/article-20170727
     * https://github.com/eefocus/deploy/commits/primary-201707
   * cirmall的编辑推荐列表和最新电路下载列表添加广告位，已上线 【100%】4
     * https://github.com/eefocus/cndzz/commit/cd5a85ffae377a736da29518e0ebf1ae5239f0ee
     * 涉及到数据的添加，管爷指导在home.js上可以添加对应路由的数据
```
 exports.circuitList = function(req, res) {
    var user = req.user;
    async.parallel([
        function(callback) {
            circuitLib.getFrontTopCircuits(user, config.homepage.topCircuit.count, callback);
        },
        function(callback)  {circuitLib.getNewPurchaseCircuits(user,config.homepage.newPurchase.count,callback);
        },
        //获取D5的广告信息
        function(callback) {
            Ad.getAdKey({}, callback);
        },
        //results[3]
        //获取页面模板
        function(callback) {
            templateContentLib.getAllTemplatesData({}, callback);
        },
        // More Here
     ], function(err, results) {
        if (err) {
            logger.error(err);
            return res.redirect('/error/500');
        } else {
            var topCircuits = results[0];
            var newPurchaseCircuits = results[1];
            var adKey = results[2];
            var templates = results[3];  

            var context = new Context(req);
            var pageSize = context.getPageSize(); //每页显示数量
            var pageIndex = context.getPageIndex();

            circuitLib.getNewCircuitIds({user:user}, pageIndex, pageSize, function(err, objectSet) {
                res.render('circuits/newCircuit', {
                    title : "最新上传电路图-电路城",
                    user : req.user,
                    topCircuits : topCircuits,
                    newPurchaseCircuits : newPurchaseCircuits,
                    pagination : objectSet.pagination,
                    pageurl : '/circuits/newCircuits/page/:page',
                    latestCircuits: objectSet.items,
                    //以下为新加参数
                    ip: utils.getClientIp(req),  
                    adKey : adKey,
                    templates: templates,
                });
            })

        }
    });
}
```
#### 2017/09/26
   * 主站移动端广告位添加 【90%】7
     * 一般涉及到主站移动端的主要就是以下几个链接，涉及的分支有primary和article  , 此次修改使用的新的分支
       * http://www.eefocus.com/article/m/
         http://www.eefocus.com/sensor/m/list
         http://www.eefocus.com/activity/m
         http://www.eefocus.com/blog
       * 需要配的host
         192.168.0.5  asset.semidata.info   #文章系统的一些图片和样式
         192.168.0.5   www.eefocus.com
         更新样式需要后台发布资源    engine.eefocus.com、main.eefocus.com
  

#### 2017/09/25
   * 例会  1.5
     * 例会关键词 ： 感兴趣的课题；质疑运营的需求； 网站大规模改版
   * 表单整体上线，自测是否影响线上活动，只要把主站host配成0.5，调用的表单模板就可以是测试环境的模板了。目前把修改的js暂时放在了oe ---->source/assets/js/aq_iframe_phone.js  中，命名为aq_iframe_phone_create(data),想当于重写了涛涛之前的那个方法，保留了原始方法q_iframe_create(data)-->(查看目前大部分活动都调用这个方法)【100%】4
   * 爱板经验频道首页幻灯片要求带滑动效果  【100%】1.5
    

#### 2017/09/21
* 表单外框调用js方法调整，昨天的两个问题已经修复。明天需要确认一下已修改的模板是否影响pc端原本的样子 【90%】  7
  * 跟刘卓确认了一下，现在使用的模板只有带notification后缀的，一共7个模板，如下
  ```
   主题要选eefocus  这样才能在调用的时候去掉模板本身的头和尾
   eeboard forum leads notification  比较丑的，必填红心在右边的
   http notification      很简单的那款，必填红点在左边的
   leads notification   带小红点滚动条的，移动端，小于737宽度则不调用这个红点的插件，高度100%
   zhuzhan-horizontal-notification  比较简单的表单，带一条虚线的
   eeboard-horizontal-notification   带蓝色标签的模板，常用作爱板调查表单用，单选多选可以预定义
   custom-notification     这款有个验证的插件，错误了会弹个框出来的，手机端的话，没填的会自动定位到没填的框中。不带小红点的，这个表单的开始时间和结束时间选项不出来，可能有问题
   eeboard plunify notification   带小红点滚动条的 头部带胶带纸条的，这个胶条移动端我给隐藏了，占地方

  ```

*  调用还是简单点的好

  ```
var _continue = function() {
    var aq_lockmask = document.getElementById("aq_lockmask");
    var aq_outside_myform = document.getElementById("aq_outside_test");
    aq_lockmask.parentNode.removeChild(aq_lockmask);
    aq_outside_myform.parentNode.removeChild(aq_outside_myform);

    iframe_url = '';
    alert("表单提交完成，这里可以加一些提示信息~");
}
var url="http:\/\/www.eefocus.com\/surveys\/240?source=www.eefocus.com&uid=3004339&redirect=http%3A%2F%2Fwww.eefocus.com%2Factivity%2Ftektronix%2Fcusredirect&token=3c6a033f75a0c302605d4c186d168e53&time=1505893489&type=iframe";

aq_iframe_phone_create_zm({
  id:"test", //这里的id是可以设置的，在_continue方法里可以关掉对应的窗口
  url:url,
  // isScroll:"no",  //iframe是否滚动，默认是no
  // closeR:"0",    //关闭按钮的right值，默认是15px
  // iframeH:"1000px",  //iframe的高度，默认是100%
});

  ```


#### 2017/09/20

* 表单外框调用js方法调整，效果做出来了，但是还是有两个问题，一个是在ios系统上底层的body层经过多次滑动还是会出现，二是安卓系统手机，表单的滑动不是很顺畅，感觉有卡顿。 【90%】  3.5
* 爱板上线后，又发现两个bug,星宇帮忙回滚了代码，修改后重新上线，应运营的需求，爱板首页后台移动端设置wptouch-pro每页展示条数为30条，以后注意下午下班前2小时还是不要上线的好 【100%】2.5     
* cirmall 首页和详情页的广告位位置修改，已上线  【100%】1

#### 2017/09/19
* 表单适配调整了eeboard-horizontal-notification   【100%】  2.5
* 表单外框调用js方法调整  aq_iframe_phone_create_zm() 运营不希望单独的表单跳到不想关的网站或者www.eefocus.com/surveys/229，所以尝试修改本来的弹窗样式，希望做成模拟一个页面的效果~   【50%】  4
* 根据运营后来的需求，即 “首页默认展示60条，点击更多按钮再加载20条” 上线了爱板经验频道 0.5 


#### 2017/09/18
* 例会 1.5
* 表单适配调整了http notification   zhuzhan-horizontal-notification  【100%】  3.5
* 由于周一跳电，测试环境测到最后一点后看不到网页，重新部署，来回话花费了一些时间，部署到测试环境后又发现一些问题，修改 1.5
* 和设计交流了一下，有些不需要交互的小动画，其实可以使用一些工具例如AE做出来，可以提高页面的趣味性。有个网站专门是提供一些免费的动画效果，入下
  * https://preloaders.net
  * https://www.lottiefiles.com/aep    不过试了一下，发现这个网站的动画只适合使用在app上，想插入网页中可能比较麻烦，后面有空再看一下要怎么弄
 

#### 2017/09/15
* 爱板经验频道bug修复【100%】3.5
  * 加载方式有一些小bug，默认加载的时候总是会多加载几页，后来发现是由于加载内容太多，滚动条直接自动向下滚动了，所以触发了调用数据的方法，修复了一下，最终完美了；
* cirmall头部修改上线【100%】2.5
  * 其中cirmallbbs 需要先登录cirmall首页，然后进入bbs,再去后台更新缓存才可以看到
* leads表单  http模板开始修改【50%】
   * 这个表单在后台勾选了必须登录的话，的确会自动跳转到登录页

#### 2017/09/14
* 爱板经验频道bug修复【95%】3.5
  * 其中在文章加载的时候提出的新需求，要求每60条为一个轮回，每次更新20条数据，中间要有加载动画，加载了60条之后，出现更多按钮，点击后重复之前的滚动加载方式；
* 表单调试上线 notification、eeboard forum leads notification 【100%】1.5
* cirmall论坛修改，样式调试【100%】1.5

#### 2017/09/13
* leads表单bug修复调整【6%】（4.5）
```
var _continue = function() {
    var aq_lockmask = document.getElementById("aq_lockmask");
    var aq_outside_myform = document.getElementById("aq_outside_test");
    aq_lockmask.parentNode.removeChild(aq_lockmask);
    aq_outside_myform.parentNode.removeChild(aq_outside_myform);

    iframe_url = '';
    alert("表单提交完成，这里可以加一些提示信息~");
}

var url="http:\/\/www.eefocus.com\/surveys\/239?source=www.eefocus.com&uid=3295824&redirect=http%3A%2F%2Fwww.eefocus.com%2Factivity%2Ftektronix%2Fcusredirect&token=98fd931fa099a342c5f144fa7a19fc20&time=1505268200&type=iframe";
//new
aq_iframe_phone_create({
  id:"test",  //这里的id是可以设置的，在_continue方法里可以关掉对应的窗口
  url:url,
  isScroll:"no",  //iframe是否滚动，默认是no
  closeR:"0",    //关闭按钮的right值，默认是15px
  iframeH:"1000px",  //iframe的高度，默认是100%
});

```
* 经验频道的bug修复 【85%】（2.5）




#### 2017/09/12
* 主站pc端缩放样式调试 【95%】（3.5）
  * 主站样式修改会涉及主站首页，博客页，博客内页，以及文章系统（需要切换到article分支）
  * 本次修改顺便解决了之前线上的一个遗留问题，article主页的搜索框消失的问题
* 表单模板样式调整 【5%】（3.5） 一共有20~30个模板，需要一个一个调试
  * 229/233  --》leads notification   
  * 239  --》eeboard forum leads notification
  * 模板地址--
    * D:\GIT\deploy\usr\custom\module\survey\template\front\survey\
    * D:\GIT\deploy\usr\module\survey\template\front\survey


#### 2017/09/11
* 经验频道改版 【95%】（5.5）
  * https://github.com/eefocus/eeboard/commit/02584932bf80029a4163f34fdac3629b5e6dc7ef
  * 完成个人主页的个人经验列表的调用已经爱板首页样式调整，提交测试
* 例会（2）  


#### 2017/09/08
* 经验频道改版 【80%】（7）
  * https://github.com/eefocus/eeboard/commit/55c8b9b306fe77070dcb3dd074d76a26a96068e1
  * 经验列表样式调用问题，由于需求要滑动加载，所以采用ajax调用方式，原来为php调用，主方法都已经写好，主页的样式调整\经验文章详情页的调用\完成
  * 还需完成个人主页的个人经验列表的调用已经爱板首页样式调整，预计还需要一天的时间可以提交测试




#### 2017/09/07
* 经验频道改版 【65%】（6.5）
  * 已修改评论框的移动端展示样式，以及个人经验、相关经验的样式调整
  * 还需完成个人主页的样式调整\经验文章详情页的调用\经验列表页的调用\以及爱板首页的样式调整 ，预计还需要两天的时间
* 主站pc样式调整微调 (0.5)

#### 2017/09/06
* 经验频道改版 【45%】（4.5）
  * 已修改经验频道列表页的样式以及开发板筛选的分类标签样式等，正在修改经验文章详情页移动端样式（评论部分）
    https://github.com/eefocus/eeboard/commit/160e86840c6d93eca7ce13f4b94307f1246d75b1
* 开会（爱板资料下载会议）（2）


#### 2017/09/05
* 经验频道改版，开始进行，开分支experience-gaiban20170901 【30%】（5.5）
  * 已修改经验列表样式和头部样式，但是，经验列表如果需要使用点击加载的方式，需要星宇重新写接口，然后使用接口调用的方式
* moore8/d5头部修改上线 【100%】（0.5）
* 追查lead表单电话验证的问题 （0.5）

#### 2017/09/04
* 经验频道改版，开始进行，开分支experience-gaiban20170901 【20%】（5.5）
  * 已修改经验文章详情页下方的评论样式，其中回复需要加@“评论人”，文章详情页需要加相关推荐文章，需要星宇配合调用；
  * 已修改经验头部手机端样式，要求和爱板首页手机端相同，因为是不同环境搭建的，所以只能使用隐藏div的方式实现；

#### 2017/09/01

* moore8/yl/cirmall 添加头部fpga的logo,已确认fpga的谷歌分析链接的需求(http://www.stepfpga.com/?utm_campaign=dianzixinxigang&amp;utm_medium=navi&amp;utm_source=cirmall&amp;utm_content=stepfpga&amp;utm_term=stepfpga),其中source需要根据来源站相应修改 ,已经提交到github,跟新到测试环境，并新建了分支， 等待测试  【80%】（6h）
moore8  -->   master-head-0831
datasheet5   -->  master-head-20170901
cndzz    -->master-cirmall-mi

* 着手经验频道的改版项目

* 学习vue.js


#### 2017/08/31
* 爱板 bbs 上线前最后测试调整 【100%】（2h）
* cirmal添加头部fpga的logo,已经在本地修改，需要确认fpga的谷歌分析链接的需求   【80%】（3h）
* 学习vue.js



#### 2017/08/30
* 爱板bbs 新增需求，属于discusz论坛优化以及提交留言bug等，页面前端样式微调了一下，优化和bug修改需要等刘卓卓来了之后看。【5%】(1h)
* 学习vue.js
* moore8 手机验证新增14/17开头的，修改js文件后已提交上线 【100%】（1h）
* 了解爱板经验频道改版的需求，设计图还未确认 （1h）
* 接手爱板论坛左侧导航添加的需求，了解整理需求 （2h）



#### 2017/08/29
* 爱板bbs  231号表单样式修改，以及github的邮件需求以及issues修改，经测试bug全部修改完毕【100%】（4h）
* 学习vue.js,开始我的"hello vue"


#### 2017/08/28
* 爱板调用moor8直播列表的样式修改，已提交上线【100%】（3.5h）
  * 第一次上线后发现历史遗留问题（js去掉所有a标签的title）,目前已修复为只去掉列表的title展示
* 主站、文章系统调用moor8直播列表的样式修改，已提交上线【100%】（0.5h）
* cirmall详情页的文字添加，已提交上线【100%】（1h）
* 爱板论坛报名表单的适配手机端bug修改【20%】（1h） bbs移动端的表单调用很复杂，需要后端同学配合查找问题原因

#### 2017/08/25
* 主站首页以及文章系统调用moor8直播列表的样式修改，已提交到测试环境【100%】（2.5h）
* 爱板论坛报名表单的适配手机端bug修改【20%】（3h）

#### 2017/08/24
* 阅读会议记录，学习了解“如何高效利用github”
* 学习**markdown**
* 爱板资料页面优化需求整理，已发邮件，还差资料搜索页的数据调用和运营的样式确认，需要看星宇的时间,目前搁置
* 爱板论坛报名表单的适配手机端，等待测试【90%】（3h）

#### 2017/08/23
* 熟悉了解github项目管理流程
* 爱板资料页面优化需求
    * 需求整理与确认[90%](2h)；
    * 爱板资料搜索结果页样式调整[30%](3h)；
