**[>返回成员列表](Members)**

# Log Book 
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