# Log Book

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
           Chrome顺序：onclick -> href -> target；
           IE和Firefox顺序：onclick -> target -> href
         * 解决办法：1.直接`<a target=”_blank”>hahah</a>`； 2.通过onclick阻止浏览器默认事件；

* 修改半导体大赛-长三角地区edm
    * 主要是更换文字，图片，布局并未做多大改变；
    * 统一了整体风格、文字；

* FPGA万人大赛添加活动公告及获奖名单
    * 星宇给予数据，完善功能；
* 了解并使用Wiki
***
>MarkDown小提示：
* 无序列表
    * 可使用 *** ---
* 有序列表
    1. aaa
    2. bbb
    3. ccc
* 强调
    * *em*
    * _em_
    * **strong**
    * __strong__
* link
    * [链接](http:www.baidu.com "baidu一下")
    * <http://www.baidu.com/>
* image 

    ![图片说明](http://www.eeboard.com/wp-content/themes/eeboard/images/activities/fpga-contest/home-qq.jpg)
* 分割线
    ***
    ---
> 空格+回车，即可换行。