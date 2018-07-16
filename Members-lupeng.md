**[> 返回成员列表](Members)**
### 2018/07/12
   * 部署线上jenkins的主站，文章，moore8发布系统,并进行测试，
   * 更新cirmall出现卡在git pull的阶段，设置代理依然是卡在pull阶段，后来发现代码无法正常使用，更换代码恢复正常
### 2018/07/11
   * 部署线上jenkins的代码发布系统
   * 社区使用电脑因为不小心摔到，造成电脑无法启动，开机没有响应，打电话给dell报修
   * 高钟晶需要主站下载记录，筛选所需要的记录
### 2018/07/10
   * 线上安装docker-ce 安装成功后发现无法启动，排查发现/etc/docker/daemon.json无法生成文件，手工添加文件，可以启动，拉取jenkins后无法成功启动，最后拉取和测试环境一样的版本，可以成功运行
   * 部署线上jenkins的代码发布系统
### 2018/07/09
   * **更新代码**
     * eeboard eeboard/shop
     * article
     * cirmall
   * 英飞凌无法下载，清理后台缓存就可以了
   * 因为线上需要安装docker 之前的系统版本比较旧，重新安装centos7,因为线上是kvm安装需要借助vnc远程控制，在防火墙iptables 中增加端口转发

***
### 2018/07/06
   * **更新代码**
     * 社区
   * 更新客户stmcu.com.cn的代码，并按韩坤的要求提供代码路径给客户
   * 早上有人反应各个网站很卡，经排查发现带宽不够使用，后询问得知是蹭热点导致
   * 配合星宇更改线上eeboard代码目录
   * 清理线上垃圾文件
### 2018/07/05
   * 配合晓诗把线上服务器资料整理一遍
   * 写脚本配合刘卓导出rohm社区资料，并放到百度云上
### 2018/07/04
   * **更新代码**
     * 社区
     * 主站
     * moore8 
   * 配合星宇在测试环境sso加上跨域请求配置
   * 配合晓诗清理了一下线上无用的虚拟机，并清理一些没用的缓存文件
### 2018/07/03
   * **更新代码**
     * eeboard/bbs
   * 配合星宇配置测试环境rohm 的https
   * 测试反应测试机器找不到，我找了半天也没有找到，后来配置安装虚拟机供测试人员使用
### 2018/07/02
   * **更新代码**
     * moore8
     * eeboard/shop
   * moore8用户密码忘记，重置用户密码
   * sso 偶尔出现502，查代码并没有什么问题，重启清理内存空间，就好了
   * 配合刘卓导出主站下载数据
   * 配合赵蜜上传主站文件
***
### 2018/06/29
   * **更新代码**
     * moore8
     * 主站
   * 配合星宇关站moore8并更新数据库
   * d5 数据库需要去掉符合筛选条件的元器件
   * d5线上后台无法登录，排查服务有挂掉，重启服务
### 2018/06/28
   * 线上客户 stmcu.com.cn 上线正式代码，因为之前只是搭配测试环境并没有改动正式环境，所以把线上正式环境也改动了下，并更新最新代码
   * stepfpga 因为论坛垃圾贴太多被禁，删除所有垃圾贴，并恢复正常访问
   * 配合刘卓恢复线上rohm社区数据库
### 2018/06/27
   * **更新代码**
     * 主站
     * 文章
     * moore8
     * cirmall
     * search
     * eeboard
   * 早上发现infineonic还有垃圾贴子，看了下发贴人，新注册会员就有很高的积分，反应给刘卓处理
   * 配合星宇更改线上社区安装新的插件，并更改社区更新脚本
   * 配合晓诗线上主站开启https 并清理一些没有用的配置
### 2018/06/26
   * **更新代码**
     * 主站
     * 文章
     * moore8
     * cirmall
     * search
     * eeboard
   * 早上发现infineonic服务器服务有问题，发现有大量垃圾贴，通知运营，运营人员发现垃圾贴比较多，没办法手工删完，要求从数据库中删除，先按条件时行删除，发现有的垃圾贴并没有删除，按条件删了好多次并没有全部清理干净，后按时间清理，并清理缓存，发现标题还在，后研究要重新构建贴子，恢复正常
   
### 2018/06/25
   * **更新代码**
     * 文章
     * 主站
     * moore8
   * 配置客户线上测试环境，并导入数据库，因为代码量大，且客户连接github比较慢，所以一直持续时间比较久
   * 根据韩坤要求，sendy发送的邮件打开比较低，筛选发送邮件日志
***
### 2018/06/22
   * 测试环境主站文章系统部份页面无法打开，排查是因为主站和文章域名冲突。
   * 客户stmcu.com.cn发的文章丢失找不到，排查发现文章只有6月1号，现在只能找到管理员操作记录日志，导出发给韩坤，同时也发现一些数据库账号设置不够安全
   * 测试环境新增加两台虚拟机用于日志分析系统
### 2018/06/21
   * **更新代码**
      * moore8
      * 社区
      * eeboard
   * 韩坤反应sendy发送邮件后，查不到发送记录，排查代码找到数据库表中记录，发现并没有记录发送过的信息，不知道是不是运营人员删掉了，提醒他们注意的
   * 在客户提供的服务器上搭建stmcu.com.cn测试环境
### 2018/06/20
   * 刘洋电脑莫名其妙的卡住了，排查也没有发现中毒迹象，发现有几个程序一启动就占用大量资源，取消开机自动启动功能，在观察
   * 配合晓诗做本地的elk日志分析系统 
   * 搭建docker环境的stmcu.com.cn
### 2018/06/19
   * **更新代码**
      * account
      * eeboard/bbs
   * 配合星宇调试线上sso代码,因为线上加了opcache所以需要改动重启
   * url.eefocus.com分析日志出错，排查发现之前做了新的日志收集系统，忘记url.eefocus.com本地需要保留一份，修改收集系统
   * 配置老板给的极路由，因为比较多，所以花了点时间
***
### 2018/06/15
   * **更新代码**
      * 社区
      * eeboard/shop
   * 筛选sendy邮件发送用户一年的打开情况
   * 投放linear 7月份的banner
   * 学习jenkins配置方法
### 2018/06/14
   * **更新代码**
     * eeboard jingyan
     * cirmall
     * 社区
     * moore8
   * 导出sendy cirmall@eefocus.com一年的不同用户组打开邮件的用户
   * 研究jenkins
### 2018/06/13
   * **更新代码**
     * eeboard
     * 主站
     * 社区
   * 配合刘卓更改线上rohm社区数据库
   * 发现41 有黑客通过redis服务连接进而更改crontab里的任务，
      - 因为redis是之前安装用于elk，后来日志收集换成阿里云上，因为redis配置的是bind 0.0.0.0一直没有关掉reis，没有加防火墙，关掉redis，并增加防火墙安全措施，并清理crontab的任务
   * 研究jenkins
### 2018/06/12
   * 配合星宇更改所有社区代码目录，并更新社区代码
   * 测试环境cirmll出现500，排查错误日志，发现是数据库存储过程没有了，导入存储过程
   * 线上openhw的文章页有问图片不显示，排查发现因为迁站，之前上传的图片并没有在data目录下，把所有图片拷贝到新站data下
   * eeboard又出现白屏，把redis改成memcache，并进行观察
### 2018/06/11
   * **更新代码**
      * 文章
   * eeboard服务器突然出现白屏，检查发现redis用满，清空redis
   * openhw出现用户需要15分钟后才能登录，删掉数据库登录失败记录就可以
   * d5 服务器没有问题，并切换到线上
   * 测试环境文章系统部分链接无法访问，经常location不知道被注释掉，放开即可
***
### 2018/06/08
   * 因为moore8配置https需要调用一些站资源需要改成https，所以申请各个站的证书，用于配置https
   * 筛选高钟晶需要主站的文件
   * 研究朱澍东搭建的环境
### 2018/06/07
   * **更新代码**
      * 主站
      * moore8
      * eehub
      * cirmall
   * 修复d5新服务器一些小问题
   * 研究朱澍东搭建的环境
   * 筛选韩坤提的mail log日志
### 2018/06/06
   * **更新代码**
      * 社区
      * eeboard
   * 英飞凌无法上传附件，经查发现代码目录不一致，更新缓存就好了
   * 配合刘卓调试线上infineon社区
  
### 2018/06/05
   * 修复线上eeboard/bbs陈烨提的问题,并将线上切换到新服务器
   * 配合星宇删除线上广告数据 
   * 修复同事网络问题
   * 杨侗蓉mac外接显示器模糊，开始以为显示器问题，换成刘卓mac试了是正常的，又换数据线还是模糊，百度半天也没有头绪
### 2018/06/04
   * **更新代码**
     * 社区
     * account
   * 测试环境主站404页面，排查因为之前有把线上数据库导入到测试环境，冲掉之前的增加的字段，新建字段即可
   * 搭建stmcu.com.cn 因为粗心一直导致重写出问题，实际不需要重写
   * 配合星宇配置moore https
***
### 2018/06/01
   * 筛选主站点击数
   * 配合星宇更新线上eeboard代码
   * 搭建stmcu新环境
### 2018/05/31
   * **更新代码**
      * 主站
      * account 
   * 配置测试环境 rohm  adi 
   * 配合dell人员更换电脑硬盘，并测试
   * 配置老板5台极路由
### 2018/05/30
   * **更新代码**
      * 社区
      * 主站
      * 文章
   * 配合星宇导出数据库表结构
   * 将线上数据库备分并导入到测试环境
   * 配合刘卓安装线上社区插件
   *　因stepfpga运营无法正确反馈信息给服务器拖管商，联系stepfpga虚拟机拖管商，并反应情况 
### 2018/05/29
   * 排查stepfpga注册发送邮件失败
     - 排查发现调用第三方接口有问题的，邮件由韩坤负责咨询没有修改，也没有白名单之类的，咨询服务器拖管商
   * 修复新搭建的eeboard服务器问题
   * 配合星宇导数据
   * 修理dell电脑，因为强制关机造成系统出错，后跟dell技术咨询，需要重新安装操作系统，不知道什么原因，安装过程巨卡，安装完系统反应也很慢，找dell的人过来自己检测 
### 2018/05/28
   * d5 后台数据无法下载，因为之前有更改过用户，所有没有权限下载
   * 然后发现/data/vhosts/www.moore8.com/src/config里多出一个shell文件夹，咨询星宇后发现里面全是木马。开始查日志，发现shell文件夹里的内容大概是17:30左右传上来，继续查源头。通过/opt/vhosts/www.moore8.com/www/moore8/logs/里记录的日志发现stat_code从15:50左右开始有异样，查看stat_code文件，发现多处了一句话木马。stat_code会被所有页面调用，所以看到日志里很多POST /, POST到主页。查日志，发现有修改记录，星宇说这个是管理员登录后台就可以修改，应该是moore8超管权限被爆破了。查看日志，确实有很多admin/login尝试登录的记录。星宇去掉了后台的这个功能，并通知摩尔吧修改密码。
  * account 登陆问题
    - 星宇发现开发模式被莫名开启。
    - 联想到摩尔吧的攻击，查看日志发现确实攻击了account的数据库。新建了用户，改成了超级管理员。并修改了页脚内容。
***
### 2018/05/25
   * **更新代码**
     * 社区
     * eeboard
   * 线上有人反应moore8登陆不了，后有人反应jsedu也出现同样情况，配合朱澍东调试线上sso代码，发现是session问题，但一直没有找到问题点，后晓诗改了session名字，可以了，不过是强制全部的 session失效，后续还是有问题的

### 2018/05/24
   * **更新代码**
     * 社区
   * 查找d5  google500情况，和晓诗讨论了下，应该是关服务器产生的影响
   * 更改北京李昭那边提的两个域，eefocusmail.com用于发邮件，研究关于配置新域名用于发送邮件
   *　配合朱涑东搭建环境
### 2018/05/23
   * **更新代码**
     * cndzz
     * d5
     * eeboard shop bbs jingyan
   * 配合星宇更改线上moore8代码目录
   * 排查线上openhw登陆502和登陆跳转到首面和没有登陆一样，排查发现sso代码升级，一些函数不支持，openhw之前用更新包方式有问题，所以一直是替换文件的，前段时间调整好了，用打包更新，朱澎东重新提交代码恢复正常
### 2018/05/22
   * **更新代码**
     * eeboard
     * openhw
   * 上线d5关联广告数据库
   * 配置d5新服务器，因为后台不清楚，导致配置的时候花了点时间
### 2018/05/21
   * **更新代码**
     * eeboard bbs shop jingyan
     * d5
     * cndzz
     * openhw
     * eefocus
   * yanzhoureng论坛按东岳要求进行关闭
   * 用户openhw论坛登陆不上，提示密码错误次数过多，15分钟后在试，删除数据数表中登陆限制的ip恢复正常
   * 配置d5新的服务器
***
### 2018/05/18
   * **更新代码**
     * eeboard eeboard/bbs eeboard/shop jingyan
     * cndzz
     * moore8
     * eehub
     * cirmall
   * 投放广告banner
   * 导出线上主站点击数
   * 配合刘雷导出cirmall数据库
### 2018/05/17
   * **更新代码**
     * moore8
     * cndzz
     * eeboard eeboard/bbs eeboard/shop jingyan
   * 排查线下sendy新增用户出现白屏，发现升级后apps数据表需要增加三个字段campaigns_only，templates_only，lists_only
   * 新配置的eeboard/bbs服务器经常出会现404，调试代码发现没有权限写入log日志，修改权限即可
### 2018/05/16
   * 配置eeboard的新环境服务器 d5 openhw
   * 调试openhw因为更新出现白屏，发现是因为nginx和php用户调整后无法创建  simplesamlphp.log 加入软链接就好了
   * eeboard/bbs后台经常跳出，排查是因为要修改线上跳转503页面的proxy_redirect 与原有的配置冲突，注释就好了    
### 2018/05/15
   * **更新代码**
      * 主站
      * 文章
      * eeboard
      * eeboard/bbs  eeboard/shop jingyan
      * cndzz
      * d5
   * 配置新的服务器用于eeboard/bbs shop jingyan
   * 配合美琴查看要切换备案的网站
   
### 2018/05/14
   * **更新代码**
      * eeboard/shop
   * 配合刘卓更改线上account数据库
   * 修理洋洪云电脑
   * 把d5处理数据脚本，合并成一个连续运行的脚本
   * 克隆虚拟机
***
### 2018/05/11
   * **更新代码**
      * 主站
      * moore8
      * eeboard
      * 社区
   * d5被挂码，发现是和社区的码是一样的，后和晓诗讨论，等eeboard/bbs服务器处理好，在处理d5，临时对d5代码更新，并加固权限
   * eeboard 使用新的插件，发现有几张图片不见，发现新的代码路径和旧的不一样，上传图片到新路径
     - eeboard反应后台编辑文章保存会出现空白页，排查redis爆满，后page_cache缓存改为memcached后页面恢复正常
   * 配合星宇在线上moore8新建代码目录 
   * 配合晓诗处理eeboard/bbs因为恶意代码被百度收录的链接，返回404
 
  
### 2018/05/10
   * **更新代码**
      * cirmall
      * openhw
      * 社区
      * eeboard
   * 更新线上wordpress 插件，开始遇到插件必须要在根目录下生成nginx.conf,更改用户及权限，以便于生成文件，后来遇到移动变成pc端样式，后经查看插件用途发现无法分开缓存移动端与pc端，决定不缓存移动端
   * 配置新安装服务器
### 2018/05/09
   * **更新代码**
      * 主站
      * 经验
      * cirmall
  * 用python写的d5分析脚本处理数据，导入到数据库中，经美琴测试ok
  * 安装服务器操作系统
  * 配合美琴更改eeboard配置及插件，因为权限问题导致插件无法删除，修改权限，及php和nginx启动用户即可删除
### 2018/05/08
   * **更新代码**
     * 社区
   * 早上有人反应社区慢，排查发现服务器没有什么异常，查看加载网页有adi.eefocus.com/member/join/joinButton/ 比较慢，在服务器上配置host走内网，并安装opcache扩展，以缓存服务器执行的php代码
   * 查找eeboard/bbs论坛木码，重新部署代码，覆盖被修改的木码，并加固一些权限，后续跟踪查看
   * 筛选 rf发送的edm邮件，并进行筛选 
   * 安装服务器
### 2018/05/07
   * **更新代码**
     * 主站
     * sso
  * 线上sso服务器升级php到7
***
### 2018/05/04
   * **更新代码**
     * 主站
     *　社区
     * moore8 
     * eeboard/shop
     * 文章
     * eeboard
  * 文章上线出现问题，排查发现需要提前在数据库中新建部份表，由于没有新建导致无法访问
  
### 2018/04/27
  * 查看eeboard 线上访问错误日志
  * 配合美琴配置测试环境新的插件W3 Total Cache
  * 配合杨涛更改线上eeboard代码
  * 改写d5处理数据的脚本
### 2018/04/26
  * **更新代码**
     * 社区
     * eeboard
     * moore8
     * cirmall
  * 排查线上eeboard升级php7产生的错误
    - 更改数据表字符集
    - 将ALTER TABLE wp_redirection_404 CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci; 
  * 将d5处理数据的脚本，用python编写
### 2018/04/25
  * **更新代码**
    * eeboard
  * 排查eeboard测试环境php7的问题
  * ti项目在测试环境可以正常使用，线上不可以，排查是有被禁掉，
  * 配合美琴测试eeboard测试环境
  * 升级线上eeboard的php7
  * 检查edm发送maillog日志
### 2018/04/24
  * **更新代码**
    * eeboard/bbs
    * 主站
    * 社区
    * crimall/bbs
    * eeboard
  * 线上eeboard切换到php7 出现session无法读取，后改成memcached然后报sql语句错误，恢复成php5,把测试环境配置成php7，并把php和nginx用户改成和线上一样的nobody，并进行测试
  * 兖州人有广告被刷严重，删掉广告，恢复正常
### 2018/04/23
  * 把之前php处理d5数据转成python语法
  * 处理docker环境main.eefocus.com登陆出现的问题
  * 测试环境eeboard已经安装了php7.2.3,扩展都已经安装，但查询后提示没有安装扩展，查询提示扩展路径扔为旧的路径，排查为什么没有变更成新的，但没有什么进展，把php升级成7.2.4扩展的路径变成7.2.3,继续排查
***
### 2018/04/20
   * **更新代码**
     * 主站
     * moore8
   * 投放的广告李申反应广告会不定期不出现，经分析是他在刷广告的同时，别人也在访问页面，因为广告是轮询，所以会造成有些广告已经播放过
   * 配合星宇更改eeboard数据库
### 2018/04/19
   * 线上eeboard 和线下测试环境安装php7.2 
     - 因为memcached并没有很好支持php7所以费了点时间，在git找到libmemcached用于支持memcached
   * 配合星宇更改线上eeboard增加log目录用于记录，更改更新脚本
   * 更新新社区目录结构，更改更新脚本
   * 给新员工安装电脑
### 2018/04/18
   * **更新代码**
     * 社区
     * 主站
   * 投放广告
   * 配置老板的极路由器用于翻墙
   * 统计公司所有域名，以便于下一次加入sso证书中
### 2018/04/17
   * **更新代码**
     * 社区
     * eeboard/bbs
   * 选够服务器硬盘 
   * 配合杨涛更新线上openhw
   * 配合刘卓更改线上主站代码
   * 排查陈烨提示的dev.bbs.cirmall.com 的cdn图片显示问题，测试环境没有该图片，临时上传一张恢复正常

  
### 2018/04/16
   * 把线上sso证书更换成泛域名证书，并配置自己动化更新
   * 维修服务器，初步判断有硬盘问题
   * 给新来同事安装电脑
***
### 2018/04/13
   * **更新代码**
     * eeboard/bbs
     * 社区
   * 配合刘卓配置线上新社区rohm
   * 开启wordpress wp-super-cache，因为有错误，无法定位cachehome一直出现警告信息
   * 修复运营连接VPN ，因为空间用满
### 2018/04/12
   * eeboard st社区很卡排查（没错排查了一整天）
     - 发现61缓存服务器只有100M的带宽，eeboard的redis和社区memcache占满了全部带宽
     - 把st社区的memcache移到了103，61的流量下来了，网站也不卡了。
     - 但是103上并没有看到很多于社区服务器的交互，非常奇怪，继续排查。
### 2018/04/11
   * **更新代码**
      * openhw
      * 文章
   * 排查线上cirmall/altium 打不开
     - 因为 wenda.cirmlla.com没有开启的原因
   * 配合星宇更新ti关联广告
   * 排查社区木码，发现st社区forum/uc_server/data/avatar下有不明文件，像是利用头像漏洞，已经删除
   * 更新ti厂商给的数据，发现d5数据库中有相对应的元器件已经存在，并且source字段中的360url相同，询问星宇，把之前旧的一样的数据删掉，增加新的数据

### 2018/04/10
   * **更新代码**
      * 主站
   * 运营发来ti资料导入数据库中
   * 解决新的社区服务器权限问题
   * 排查社区data下面的木马，发现st 社区uc_server下面有木马，已经做了相关处理，并在线上进行还原，并研究相关处理方法
### 2018/04/09
   * 配置社区新的服务器
   * 配置测试环境dev.bbs.cirmall.com 七牛云的cdn
   * 清理刘洋的电脑，垃圾太多了，导致电脑慢
***
### 2018/04/08
   * **更新代码**
     * eeboard/bbs
     * 主站
     * moore8
   * 排查线上主站被挂码，发现是老主站，并关闭一些不用的二级域名
   * 配合刘卓新建社区
   * 给新来的同事安装电脑，因需要购买备用电脑，并在京东上进行对比
### 2018/04/04
   * **更新代码**
     * 主站
   * 将爬虫数据和运营给的数据统一上线
   * 配合刘卓更改线上数据库
   * 排查社区被挂码
   * 测试环境php降级
### 2018/04/03
   * **更新代码**
     * 主站
     *　bbs.cirmall.com 
     * account.eefocus.com
   * d5测试环境导入数据，出现重复，检查发现原来的脚本不是update重新恢复，导入就好
   * 谭媛媛的数据导入到测试环境，原先讲导入到中文描述，后又要求，有英文要求导到英文描述中
 　* 检查moore8是否有代码被篡改，没有查到更改记录，继续排查上传目录
### 2018/04/02
   * **更新代码**
     * openhw 
   * 配合星宇导入厂商关联广告
   * 将爬虫数据导入到测试环境测试
***
### 2018/03/30
   * **更新代码**
      * bbs.cirmall.com
   * 查看报警发现昨天晚上11点多eeboard 服务器压力很大，经排查发现有wp-cron在运行，后爱板网人反应502发现压力很大，数据库的mysqlbinlog一直在狂写占据空间
   * QQ群里有人反应用户登陆502,配合刘卓排查
   * eeboard测试环境安装php7,并安装相应的扩展
### 2018/03/29
   * 升级eeboard ，并根据提示更改文件权限，顺利关掉插件，经过测试环境测试，线上升级顺利，没有发现其它什么问题
   * eeboard pc端页面变成移动端，之前我们做了varnish做为缓存，重启发现并没有正常，继续排查发现wp-content下有一个cache，删掉恢复正常，并不知道cache是那个功能 生成，有和星宇讲，让他查看
   * 整理爬虫所有资料，并转换格式，发现与星宇之前的资料少一个datasheets360的详情页链接，改写爬虫规则
   * 改善爬虫爬取规则，测试效果良好，可以用一个ip爬虫大量数据，不过频率太高还是容易被403,继续寻找规则
   
### 2018/03/28
   * **更新代码**
     * eeboard/shop
   * 配置varnish 负载，一直没有成功，语法正确还是显示错误，不知道是不是版本的问题，需要继续研究下
   * 配置线上eeboard服务器，安装nginx并替换apache ，中间发现无法跳转登陆，经常排查无法写入日志，
   *　整理爬虫爬下来的所有数据，并导入到临时数据库中
   * 根据业务删选gg访问日志，并把所有的ip归属地相应的查出来
   * 把线上eeboard备份数据库恢复到测试环境，测试线上出现的问题

### 2018/03/27
   * 升级 wordpress 并提前备份数据库
    - 因为升级导致资料空白，经常排查没有发现问题点，最后恢复到没有升级前状态，在测试环境检查
   * 整理ti给的第二批资料，准备导入到数据库中
   * 因为没有摸索到datasheets360 封锁规则，暂时无法进一点完善爬虫 

### 2018/03/26
   * **更新代码**
      * eeboard
      *  主站
   * 整理ti  厂商资料导入到d5数据库
   * 完善爬虫规则，因为爬的比较频繁导致代理池被用完，寻找代替资源
***
### 2018/03/21
   * 配合刘卓升级线上cirmall论坛
   * 因为需求需要d5数据每周定时更新，编写脚本，但不确定客户数据表对应d5数据库的字段，已提给运营确认
   * 配置测试环境cirmall论坛cdn
### 2018/03/20
   * 运营使用的vpn无法连接，检查发现服务器，无法远程登陆，只能重启，恢复正常
   * engine.eefocus.com后台页面混乱，检查发现css样式被更新修改，刘卓重新提交恢复正常
   * 配置bbs.cirmall.com 外网访问测试环境，以便于cdn的配置
### 2018/03/19
   * **更新代码**
      * 主站
      * 文章
      * account
      * sso
      * search
   * 因为升级eeboard/bbs discuz版本，造成服务器压力过大，无法访问
      - 查看所有的log日志，没有发现问题点，后排查代码，发现网站地图插件执行5s左右，关闭插件网站恢复正常
   
### 2018/03/16
   * 配合美琴设置本机的docker环境，以及数据库
   * 按刘卓需求更改测试环境主站tag跳转规则
   * 检查线下主站TeConnectivity附件下载提示参数错误
      - 重新上传附件就好了，怀疑附件中pdf有问题
### 2018/03/15
   * 研究cirmall使用七牛情况
     - cirmall并没有使用七牛的cdn,只是使用了七牛的上传附件件为下载功能
     - 以discuz使用cdn，需要在discuz后台配置使用cdn的静态目录，
     - 需要在七牛上面新建一个子域名，再在dnspod上配置子域名的cname指向七牛
     - 静态文件的刷新cdn缓存策略，一种是主动，主动抓取需要确切的url链接地址，一种被动等七牛过期时间抓取
### 2018/03/14
   * **更新代码**
      * openhw
   * 配合刘卓更改docker环境
   * 研究七牛的cdn 
### 2018/03/13
   * 测试七牛自动上传工具 [上传脚本及工具](https://github.com/eefocus/DevOps/wiki/%E8%87%AA%E5%8A%A8%E5%8C%96%E4%B8%8A%E4%BC%A0%E4%B8%83%E7%89%9B%E4%BA%91%E9%85%8D%E7%BD%AE)
   * 投放banner广告
###  2018/03/12
   * **更新代码**
      * 社区
      * sendy
   * 升级docker环境php7,并配合刘卓测试
***
### 2018/03/09
   * 研究七牛自动上传工具
   * 配合刘卓升级199 docker环境eeboard/bbs
 
### 2018/03/08
   * **更新代码**
     * eeboard
   
   * 筛选mail日志
### 2018/03/07
   * **更新代码**
     * 主站
     * eeboard
  * 继续加固社区权限
    - 因为nginx 和php-fpm的用户更改导致，社区附件无法下载，更改fastcgi_temp 权限
    - gg 因为权限问题，部分功能不能使用，临时解决是把代码用户改成和nginx用户一样，恢复正常使用
  * 筛选EMD邮件日志信息
### 2018/03/06
   * 清理社区服务器被中木马
      - 根据服务器木马内容，是反弹shell脚本，看到木马是www用户，排查社区网站访问日志，最大可能是infineonic,但是没有查到具体的日志内容，
      - 调整社区服务器的，nginx 与php-fpm的配置，加固权限
### 2018/03/05
   * **更新代码**
       * 主站
       * 社区PI后台功能修改需求
   * 挺好理stepfpga 网站登录问题
     * 因为时间问题造成stepfpga登录无法跳转到论坛，更新linux服务器时间
   * 给新来同事安装电脑
***
### 2018/03/02
   * **更新代码**
      * 主站
   * 配合刘卓修复测试环境数据库配置
   * 申请购买新的显示器
   * moore8安装电脑
### 2018/03/01
   * **更新代码**
      * 文章
   * 学习banner广告投放
   * 新来同事安装电脑
   * 配置docker php7 
### 2018/02/28
   * **更新代码**
      * eeboard/bbs
   * 配合乔玫筛移过te_connectivity日志
   * 学习gg投放banner广告
   * 给乔玫mac安装打印机
### 2018/02/27
   * **更新代码**
      * 主站  与非网主站改版需求
   * 移动网络不能访问公司网站
      - 排查用户的移动网络路由不到网站，让用户路移动反馈
   * 筛选访问te_connectivity 日志
### 2018/02/26
   * **更新代码**
      * 文章
      * account
      * 主站
      * sso
      * cirmall
      * moore8
      * eeboard/shop
      * jingyan
   * 文章502
     - 因为更新文章重启php服务没有权限更改文件，导致重启失败
   * 线上cirmall付费下载文件出现提示文件不存在
     - 排查七牛付费私有的项目下没有文件，上传对应该文件
    
***
### 2018/02/12
   * **更新代码**
      * account 关于社区的注册页样式优化
      * eeboard 2018贸泽电子智·造创新峰会页面设计文案
   * 排查d5广告链接跳转403
     - 经排查是 digiki方面的跳转问题
   * 更改moore8 docker 证书环境，配置成统一的格式
     - 因为粗心一直没有看到证书后面多1，导致一直在报错，下会注意
   * 查找cirmall bbs 创始人，主要在config_global.php 文件中有定义
### 2018/02/11
   * **更新代码**
      * account Microchip社区登录异常
      * eeboard/shop
   * 排查爱板商城后台被黑问题
      - 经过排查，发现是引用第三方图片网站被黑，刘卓替换引用
   * moore8 docker环境 ssl证书配置
      - 初步已经配置并成功运行
### 2018/02/09
   * **更新代码**
      * account  社区注册会员完善资料页面修改
      * 主站
   * 排查测试环境eeboard 资料页面404
     - 请星宇协助排查，一直没有什么进展，后把开发环境与测试环境数据库分开，然后就可以正常访问
     - 不清楚到底是不是数据库影响
   * 因为eeboard nginx配置是在docker是编写，与测试环境有点不同，按测试环境的规则改写部分 bbs的配置，经测试可以正常使用
### 2018/02/08
   * **更新代码**
      * 社区 社区首页开发板页面打开慢问题
   * 升级eeboard测试环境
     - 升级完后资料页面404，查看所有插件已经开启，继续排查
   * 配置moore8 线上和测试环境ssl证书
   * 给刘洋安装打印机与配置扫描仪
### 2018/02/07
   * **更新代码**
      * 社区 LPC大赛相关事项
      * 主站 TE页面制作需求
   * 乔玫 笔记本安装系统
   * 线上moore8 cirmall申请免费证书，并部署上线
   * 配合季星宇更改主站数据库
### 2018/02/06
   * **更新代码**
      * moore8
      * 主站 TE页面制作需求
      * eeboard/shop  爱板商城批量上传优惠券bug
      * 社区 PC大赛相关事项
   * 配合晓诗查询 newsletter异常数据查询
      - 经查之前有硬盘空间满造成一部份邮件未发送成功，主要邮件服务器在北京电信机房，没有加报警措施
      - 清理机器上不用文件
   * 配合晓诗查询 短链接点击和PI统计差距越来越大的问题
  * 配合赵姝查询公司部分人员收不到公司统一邮件
     - 与腾讯客服沟通，需要新建一个群组进行测试，已经提请赵姝操作，等待赵姝反馈
     - 群组里是一个一个的部门架构，而不是部门群组，有的人没有在部门架构里添加，不清楚为什么以前没有问题，将丢失的全部添加回正确的部门里，解决。
### 2018/02/05
   * **更新代码**
      * 社区 LPC大赛相关事项
      * 主站 TE页面制作需求
   * 配合美琴需求，更改爬虫规则重新爬取te页面
     - 主要是对比data-cont与a链接是否一样

***
### 2018/02/02
   * 配合美琴写爬虫抓取主站te页面 对应规则是，标签对应地址
     - 由于页面写的模板不一样，所以无法写出一个通用的爬虫去抓取，只能根据页面不同调整爬取规则
   * 社区慢
      - 发现有人在大量下载st社区压缩包
   * digikey网站无法正常打开
     - 公司内网无法正常打开digikey，但移动网络可以正常打开，初步排查可能是公司IP被对方限制
### 2018/02/01
   * **更新代码**
     * eeboard 
     * eeboard/bbs  爱板论坛帖子标签问题
   * yanzhouren网站打不开
     - 排查发现yanzhouren 欠费被停止解析
   * 配合美琴写爬虫抓取主站te页面链接
### 2018/01/31
   * **更新代码**
     * eeboard e络盟杯树莓派创意作品展示
   * NXP社区首页开发板页面打开慢问题
      - 经排查，前端js页面加载比较慢，请刘卓和杨涛解决
### 2018/01/30
   * nxpic社区页面比较卡顿，客户反应打开空显示一半，初步排查页面渲染时间比较长，交刘卓查看
   * 243docker环境无法访问外网，排查是iptables规则禁止，开放端口
***
### 2018/01/26 
   * **更新代码**
     * 主站 TE页面制作需求
   * 配置Let's Encrypt所有域名使用一个证书  
      - ./certbot-auto 执行安装
      - 需要在dnspod中加入一条txt记录，值为./certbot-auto certonly -d www.eehub.cn -d www.yanzhouren.org --manual --preferred-challenges dns  指定使用dns检测网站
      - ./certbot-auto certonly -d www.eehub.cn -d www.yanzhouren.org --manual --preferred-challenges dns 会检测dnspod中是否有一条类似 _acme-challenge.www.yanzhouren.org的记录，如果没有会随生成一串value加入到dnspod并等待dnspod解析生效
      - 需要等待dnspod中加入的记录生效，可以使用nslookup -q=TXT _acme-challenge.www.yanzhouren.org进行测试
      - 
### 2018/01/25
   * **更新代码**
     * 主站 名片录入数据汇总
   * eeboard  docker环境无法正常访问，重启docker容器提示无法连接数据库，重启宿主机器恢复正常使用
   * 研究Let's Encrypt所有域名使用一个证书
### 2018/01/24
   * 刘亚亚电脑慢
      - 安装乱七八糟软件太多，卸载，清理
   
   * 优化varnish配置策略
### 2018/01/23
   * 研究Let's Encrypt 通配符的证书申请
   * 学习自动化软件ansible
   * 例会
### 2018/01/22
   * cndzz的diagram页打不开排查发现代码无改动，配置无改动，返回200  
      - 星宇发现是2018年日志的表没有生成，应该是手动添加的， 添加完后修复。
   * 配合刘卓更改eeboard 数据库
   * 开发环境社区更新脚本有问题
      - 从21上拷贝一份到31
***
### 2018/01/19
   * **更新代码**
     * 主站  2017与非网年终活动数据采集
   * eeboard有人反映pc打开首页变成手机端样式
     - eeboard 前端加载varnish缓存了手机页面，完善user-agent加入iPhone|Mobile|iPod|Android|BB|BlackBerry|IEMobile|webOS|iPad|PlayBook|Xoom|P160U|SCH-I800|Nexus|Touch
### 2018/01/18
   * sendy的subscribers列表打开慢
      - 经查询mysql  slowlog 发现 SELECT timestamp FROM subscribers WHERE timestamp <= 1508351798 AND list = 1260 AND unsubscribed=0 AND bounced = 0 AND complaint = 0 AND confirmed = 1; 发现用了索引，但是不是最佳索引
      - 在代码中强制使用某个索引能优化很多 use index (s_list)
  * 配合星宇更改测试环境sso account
 

### 2018/01/17
   * **更新代码**
      * moore 高通第四期页面上线
   * 配合星宇更改主站rewrite
      - rewrite ^/te_connectivity /activity/TeConnectivity last; 重写成功
      - 但并没有在nginx往下走进入if匹配，而是直接进入代码
      - 在入口处重写解决问题
   
### 2018/01/16
   * **更新代码**
      * eeboard  爱板网文章点击数Bug  万人FPGA大赛页面修改
      * eeboard/bbs  用户不能登录访问的问题
   * 199 wordpress 无法访问部分包含admin路径的css文件
      - 排查发现include 中ssp 拒绝掉
      - download规则加入
   * sendy 导入用户超时，改成异步
   
### 2018/01/15
   * 199 上redis无法连接
     - 排查发现 iptables 加的规则在reject-with icmp-host-prohibited之后没有生效，调整规则
   * 美琴docker环境无法运行
     - 排查发现mysql没有运行
  
***
### 2018/01/12
   * **更新代码**
      * eeboard  爱板商城bug修复
      * cirmall cirmall和摩尔吧网站下面添加工商网监标识
  * eeboard  实在比较卡 安装varnish 作为缓存,让入口后端直接走varnish
      - 和晓诗测试环境配置varnish
      - 未登录用户访问速度比较快
      - 登录用户访问还是比较卡，因redis每次在编辑文章后都要刷新缓存，尝试关闭wp-super-cache,发现后台操作还是比较卡
      - varnish缓存配置还需要完善
### 2018/01/11
   * **更新代码**
      * eeboard/bbs 爱板论坛新页面设置调整
   * 升级DesignSpark社区 discuz并按需求更改访问并禁掉外网访问
   * sendy修改邮箱信息
     - 因为正常页面无法提交，因比较急，更改数据库
   * 199升级后redis无法连接，已经检测到服务，无法连接上，继续排查
 
### 2018/01/10
   * **更新代码**
      * 主站 2017贸泽电子智造创新大赛“项目投票”环节界面设置
      * eeboard  2017贸泽电子智造创新大赛“项目投票”环节界面设置
      * cirmall更新
   * 检查原本停用社区  DesignSpark社区域名
   * 升级199上eeboard
   * 创建win10虚拟机给星宇的QQ机器人使用
### 2018/01/09
   * **更新代码**
      * moore8 高通第三期视频页面制作
   * 按韩坤要求筛选sendy发送邮件日志
   * 配合星宇更改shop 数据库引擎
       - 备份数据库
       - 因怕有人在操作，把shop跳转到html页面，进行更改shop引擎
   * 例会 
### 2018/01/08
   * 处理d5广告数据
     - 业务要求下线数据删掉
   * 统计sendy 发送邮件情况
   * 配合美琴，安装wordpress容器，并运行
   * 线上 sso证书过期，
     - 使用第三方免费服务letsencrypt
***
### 2018/01/05
   * **更新代码**
       * eeboard  资料频道附件下载功能优化
   * 新进同事安装电脑
   * 给厂商维修服务器送回，检测，并恢复服务
     - 厂商更换电源
   * 处理sendy日志不能发送，并停止一些发送任务
     - 磁盘空间存满，已写脚本定期清理不需要的日志
### 2018/01/04
   * **更新代码**
       * d5  QQ机器人接口以及关键词统计收集
       * cirmall  cirmall折扣码问题
   * 处理邮件无法发送问题
      - 日志硬盘空间满
   * 处理sendy终止邮件发送任务
   * 配合刘雷更新cirmall数据库
***
### 2017/12/29
   * **更新代码**
       * 社区 NXP首页模块位置调整及开发板资料页面设计
       * eehub  整体头部调整
       * 主站 博客和专栏留言板块BUG
       * eeboard/bbs  爱板bug
       * sso 整体头部调整
   * 升级wordpress 
### 2017/12/28
   * **更新代码**
      * cirmall
   * 线上社区压力大
    - 排查有恶意访问，已经禁止IP
   * 升级docker环境eeboard,更改数据库恢复管理员
   * 线上137社区登录出现异常
     - 排查发现服务器时间比正常时间慢
  
### 2017/12/27
   * **更新代码**
      * 社区 NXP社区开发“切芯片”游戏
      * 文章 与非网主站改版需求
      * eeboard 
   * 配合星宇更改线上社区数据库
   * 排查线上 eeboard慢
      - 发现php日志中有提示数据库语句报错，发给刘卓检查
   * 测试升级wordpress
     - 管理员变成普通用户
### 2017/12/26
   * **更新代码** 
      * moore8  硬来网站问题修改
   * 维修服务器
      - 初步判断是电源损坏，因没有备用件，只能让卞云慧找厂商修理
   * 配合刘卓安装nxp 插件
      - 因为一直返回数据类型错误，初步排查权限问题，权限放开任然无效，后莫名安装成功了，数据库并未导入，
      - 把线上数据库表导出，导入到线上，
   * 调整eeboard  nginx版本的格式 
   * 线上社区因为升级，导至部分插件关闭，筛选出线上备份数据库数据，恢复数据表字段
### 2017/12/25
   * **更新代码**
      * eeboard/bbs  爱板论坛新页面活跃度设置调整
      * 社区 
   * 恢复测试环境stmcu
   * 修复测试环境infineonic乱坛404
   * 升级线上社区discuz，并备份数据库
   * 例会
***
### 2017/12/22
   * **更新代码**
      * 主站 贝能国际英飞凌专题页面
      * 社区 NXP首页模块位置调整及开发板资料页面设计
      * moore8  cirmall和摩尔吧网站下面添加工商网监标识
   * 修复199 eeboard测试反馈的问题
   * 排查线上eeboard慢
### 2017/12/21
   * 羊洪云电脑重新安装系统
   * 升级测试环境discuz 版本
   * 修复199 nginx版本eeboard 问题
### 2017/12/20
   * **更新代码**
     * eeboard 爱板论坛新页面活跃度设置调整
     * 主站  与非网主站改版需求
     * 文章 
   * 配置测试环境redis
   * 配置线上环境 redis服务
   * 升级社区discuz版本
### 2017/12/19
   * **更新代码**
     * 社区  社区新增功能
     * eeboard  爱板网文章点击数Bug
  * 升级线上eeboard 服务器apache 和php
  * 升级测试环境社区discuz版本
### 2017/12/18
   * **更新代码**
       * eeboard  爱板论坛新页面活跃度设置调整
       * moore8  高通系列课程页面需求
   * 配合赵蜜更改 eeboard线上代码
   * 配合刘卓更改eehub数据库
   * 升级测试环境eeboard php版 5.6.32
   * 适配docker nginx版本eeboard 
 

***
### 2017/12/15
   * **更新代码**
      * eeboard/shop  NXP首页模块位置调整及开发板资料页面设计
      * ecbcamp  硬禾实战营FPGA页面修改需求
      * 社区   NXP首页模块位置调整及开发板资料页面设计
   * 修复测试机器
   * 适配 eeboard/bbs部份
### 2017/12/14
   * 升级eeboard测试环境apache 和php 并测试
   * 配置nginx版本的eeboard环境
      - 初步适配好了wordpress 和discuz 
   * 排查线上访问慢
     - 晓诗排查发现线上有图片6M左右
     - 查看nfs 两台内存使用很满
     - rsync同时在互为备份--优化备份策略，将缓存的去掉
### 2017/12/13
   * **更新代码**
       * eeboard 爱板5周年庆活动文案
       * 主站 cirmall leas表单
       * 更新sso代码
   * 测试环境更新代码出错，恢复
   * 恢复测试环境tensilica和nxpic 数据库
   * 配合赵蜜更改线上eeboard代码
   * 查看赵碧莹电脑，没有中毒状况，初步排除病毒占用大量内存
### 2017/12/12
   * **更新代码**
       * 社区 ST社区-加入社区-用户资料表单
       * eeboard 爱板5周年庆活动文案
       * eeboard/bbs
       * eeboard/shop
   * 排查英飞凌社区帖子附件无法下载
   * 查看赵碧莹电脑
      - 初步排查内存不够使用，暂没有发现中毒程序，继续使用一两天观查一下
   * 适配老主站docker
### 2017/12/11
   * 配合星宇更改eeboard配置文件更改数据库，并更改线上和测试环境更新脚本
   * 排查docker问题
***
### 2017/12/08
   * **更新代码**
      * 主站 与非网年终活动页面设计
   * 筛选注册无效用户邮箱
   * 排查陈烨电脑docker 问题
      - encountered errors while bringing up the project恢复重置可以使用，启动容器时，出错
      - 卸载重新安装，一样报错，继续排查
### 2017/12/07
   * **更新代码** 
      * 主站 与非网周年活动制作
   * 配合刘卓导入主站数据库csv
   * 配合美琴处理docker测试环境问题
   * 筛选邮件发送失败用户
### 2017/12/06
   * 配合赵蜜更改eeboard/bbs 线上代码 
   * 配合陈烨升级社区discuz ，并处理升级过程的错误
      - 升级tensilica 过程出现错误，恢复数据库，并恢复代码
   * 处理win10 docker www-cirmall过程错误，
     - 因来会切换网卡导致docker无法识别网卡，因选switch to windows导致无法识别os 切换到swithc to linux顺得进行
### 2017/12/05
   * **更新代码**
      * eebaord 爱板网站论坛主页制作需求
      * eeboard/bbs
   * 配合美琴升级测试环境st社区
   * 处理widon10 docker环境问题
   * 配合刘雷需要导入文章数据库到测试环境
### 2017/12/04
   * 修复开发环境37无法远程ssh连接
   * 上传moore8直播视频
   * 查看eeboard 12/3 压力比较大，初步查看有IP在刷，已经封部分ip
   * DNSPOD 12/3日 提示报警 排查 cndzz 和 infineonic 
      - 查看访问日志量并不大，查看cacti入口流量与之前比较有增大
      - 初步判断与之前ddos 攻击相似，后续继续排查
***
### 2017/12/01
   * **更新代码**
      * 主站 
      * 文章
      * eeboard/bbs 论坛升级
   *　配合季星宇升级开发环境php
   *  配合杨涛更改主站代码
   *　修复同事扫描不能使用
### 2017/11/30
   * **更新代码**
      * 主站 泰克新示波器的申请试用新需求更改
      * eeboard/bbs  升级discuz
   * ecbcamp 上线
     - 因之前域名没有备案暂时下线
   * 清理线上122 /tmp下垃圾图片
   * 更改eehub  docker配置文件
### 2017/11/29
   * **更新代码**
      * 主站 贝能国际Qtouch页面设计修改
   * 修复测试环境stepfpga数据库表损坏
   * 删除moore发送空邮件
     - 因新员工不熟悉，发送4万多份空邮件
### 2017/11/28
   * **更新代码**
      * eeboard  FPGA大赛页面修改
      * 社区 NXP首页模块位置调整及开发板资料页面设计
   * 排查线上社区贴子回复慢
     - 因为防火墙导致部分IP被封锁，解封IP恢复正常
   * 筛选一年打开邮件的用户
   * 例会
### 2017/11/27
   * **更新代码**
     * eeboard wordpress文章后台添加采集的功能+经验频道首页添加吸金榜单
     * 经验 经验频道首页添加吸金榜单
     * 主站 贝能国际Qtouch页面设计修改
   * 配合星宇重写线上eeboard转发规则
   * 配合赵蜜更改线上eeboard代码
   * 配合刘卓更改线上主站代码
***
### 2017/11/24
   * 适配eehub
   * 配合刘卓调试测试环境eeboard/bbs
   * 查找线下stat.local.eefocus.com环境 
### 2017/11/23
   * **更新代码**
       * eeboard 
   * 配合刘卓更改测试环境
   * 测试新购买的电脑
### 2017/11/22
   * **更新代码**
       * openhw  OpenHW社区底部联系人信息变动
       * cirmall 
       * bbs.cirmall.com 
  * 配合杨涛更改线上文件
  * win10 docker 出错 文件路径存在，显示一直出错
     - 重启电脑解决
  * 配合刘卓检测eeboard binlog日志
  * 给同事mac安装打印机扫描
  * openhw登录匹配成功
      - 之前一直思路重写nginx规则不成功
      - 按晓诗重写php 端口 fastcgi_param SERVER_PORT 80 成功登录
### 2017/11/21
   * **更新代码**
       * eeboard 
   * 处理社区王飞燕电脑问题
      - 键盘使灵，系统毕较慢，有些莫名的进程，使用杀毒软件清理病毒继续观察
   * 帮陈烨处理docker问题
      - 因没有下载/data/vhosts中没有下载配置文件，导致出错
   * 适配openhw/bbs登录问题
     - 因跳转匹配没有处理成功
### 2017/11/20
   * **更新代码** 
       * eeboard经验  每月之星页面文字添加
       * eeboard 
   * 社区新来同事安装电脑
   * 陈烨win10 docker问题处理
       - 无法连接官网镜像,更换镜像源加速
   * 更改线上openhw上传图片目录
      - 软链接到/data/vhosts
   *  d5广告索引刷新
   * 上传github出错,请晓诗帮忙处理
   * 例会
 

***
### 2017/11/17
   * **更新代码**
      * bbs.cirmall.com
      * eeboard/bbs  添加ga统计
   * d5 广告索引刷新 
   * d5 数据库数据导入
   * openhw适配登陆问题
      - 映射8081端口,便可以登陆
   * 修理财务部何明电脑,并帮助财务部拷贝资料

### 2017/11/16
   * **更新代码**
       * bbs.cirmall 电路城论坛BUG问题
   * 适配www.openhw.org 排查登陆问题
        - 因端口不一样,造成登陆跨域问题
   * 新进员工安装电脑
   * 购买新电脑并进行比价
      - dell官方网站比京东相对贵
### 2017/11/15
   * **更新代码**
       * account  用户登录注册优化修改上线 
       * sso 
       * cirmall更新
   * 排查sendy发送邮件时间长
      - 邮件队列当中sina被拒很多,导致延迟
   * 适配ww.openhw.org 
   * win10 docker 适配器
     - 发现eeboard批处理少新建一个文件夹
### 2017/11/14
   * **更新代码**
      * 主站 ADI读书活动调查表单修改
   * 处理31开发环境无法打开主站问题
      - 配置文件出错
   * 配合美琴做win10 docker 适配
   * 配合星宇测试docker
   * 安装财务部电脑及税控
   * 适配nginx 版本bbs.cirmall.com 并重写bbs url  
### 2017/11/13
   * **更新代码**
      * ST社区功能优化需求 
      * 电路城论坛BUG问题 
   * 排查测试环境bbs.cirmall.com登录问题
      － sso配置需要增加bbs.cirmall.com域名
   * 排查开发环境主站及文章无法访问问题
   * 排查线上社区 文章慢
     － 21nfs与22互备时IO比较高影响网站
   * 更改docker适配openhw
   * 配置电脑给moore8办公室人员使用
***
### 2017/11/10
   * 配合星宇建立测试docker环境
   * 适配d5docker 环境
   * 配合刘雷查看cirmall错误日志
### 2017/11/09
   * 配合刘卓查找主站resource显示空白
       - 初步排是因为没有打开cache造成,开启后正常
   * eeboard url规则重写测试
      - /bbs/portal.php?mod=topic&topicid=2 重写成bbs
   * 在星宇测试环境上安装smb服务
   * 财务要求升级税控机器内存条至4G
 
### 2017/11/08
   * **更新代码**
       * eeboard/bbs
   * 处理stepfpga论坛打不开
      - 数据库停止运行,重启服务
   * 配合刘雷升级node 和pm2 
   * 排查 sendy.eefocus.com操作慢
     - 初步排查服务器压力和日志没有什么异常信息,建议赵碧莹在使用测试
### 2017/11/07
   * 编写测试环境bbs.cirmall.com更新脚本
   * 更新d5关联广告索引
   * 适配bbs.cirmall.com的docker环境

### 2017/11/06
   * 搭建bbs.cirmall.com测试环境
   * 测试新版本docker更新代码
       - 并适配www.openhw.org

***
### 2017/11/03
  * 配合刘卓搭建新社区环境
  * 更改eeboard/shop商城配置
  * 把美琴台式机安装操作系统
     - 因原本操作系统过慢,
     - 安装docker并检查错误
  * 高钟晶电脑显示器更换
### 2017/11/01
  * **更新代码**
      * 社区 凌力尔特社区更换logo
  * 更新d5广告索引
  * 配合美琴安装docker
  * 安装测试环境docker容器,并进行测试
### 2017/10/31
  * **更新代码**
      * eeboard Eeboard文章页详情页文字链创建
      * eeboard/bbs 爱板主页修改 bbs主页后台上传功能已经上线后出现广告的优化
      * 社区 增加社区文档显示功能
      * 老主站
  * 用户忘记密码重置
  * 使用脚本安装docker
   
### 2017/10/30
  * 排查线上st社区发现dzapp_haodai_config.php有恶意插件
       - 问刘卓之前已经停掉这个插件
  * 把线上数据导入到eeboard数据库中
  * 安装 docker测试环境
    - 因使用yum 安装版本太低,需要升级
  * 配合美琴安装新电脑用于安装win10用于docker测试

***
### 2017/10/27
  * **更新代码**
     * moore8 
  * 更新d5数据库,并更新广告索引
  * 测试windows docker安装
  * 安装xen 虚拟机
### 2017/10/26
  * 配合星宇排测试环境eeboard
     - 发现有代码有问题,星宇更改并提交
  * 测试人员,测试机器有问题
     - 重启并发现IP地址有错误,排查有人插路由器,并移除
  * 更新d5数据库,并更新d5广告索引
  * 研究docker
### 2017/10/25
  * 排查注册用户没有收到邮件
     - 后台没有查用户有注册,建议用户重新输入资料
  * 配合刘卓搭建新社区
  * 排查eeboard测试环境不能正常使用
     - 星宇发现数据库和线上的不一致,建议把数据库更新在继续排查
  * 发现线上st社区代码被恶意修改
     - 仔细研究恶意代码，发现是搜索引擎劫持，所有360蜘蛛来爬都会抓到赌博网站
     - 晓诗发现360搜出来也没有看见赌博内容，看起来目前没有被污染。
     - 继续排查
### 2017/10/24
  * **更新代码**
     * cirmall 限制并压缩了电路详情页，tag页线上传输的图片的大小
  * 社区,eeboard压力大,初步排查因为sso压力大引起
  * 培训docker技术,并测试
### 2017/10/23
  * **更新代码**
     * 主站  树莓派3大赛活动表单上线申请
     * moore8
  * 修电脑
     - 主机电源坏掉
  * 研究postfix多域名,多IP
  * 开例会

***

### 2017/10/20
  * **更新代码**
     * moore8 罗姆视频页面制作需求
  * 排查测试环境stepfpga脚本无法执行问题
     - 重启脚本服务
  * 排查线上eeboard外部IP连接服务器
     - 调整iptables 规则禁止外部IP直接连接服务器
  * 研究docker网络部分
### 2017/10/19
  * **更新代码**
     * 主站 
  * sendy-new 无法使用eeboard@mail.eefocus.com发送组邮件
     - 排查因为之前发送失败卡住,删掉失败邮件,并重置任务列表,即可以送邮件
  * 排查eeboard压力高原因
     - 筛选访问日志,发现百度蜘蛛比较多,分析不应该是百度蜘蛛造成
     - 与缓存交互比较多
     - 发现不明链接,并禁掉
     - 发现 wp-config.php被恶意修改,删除恶意代码,继续观察
  * 研究docker
### 2017/10/18
  * 更改测试环境eeboard配置
  * 开例会
  * 邮件postfix多域名配置
     - vi /etc/postfix/main.cf   
     -      virtual_alias_domains = t3t3.org  
     -      virtual_alias_maps = hash:/etc/postfix/virtual 
     -       alias_maps=hash:/etc/aliases
     - vi /etc/postfix/virtual  
     -        test1@t3t3.org  test1  
     - vi /etc/aliases   
     -       test1:     test1
     - postmap /etc/postfix/virtual  
     - postalias /etc/aliases 


  * 研究docker
     - 编写自动脚本部署docker容器
### 2017/10/17
  * **更新代码**
      * 主站 制作一个高峰论坛页面
      * sendy-new代码更新部署
  * 删除线上st社区cache缓存
     - 因为cache文件过大,无法后台删除,
  * 替换线上eeboard文件
  * 排查前一天晚上microchip社区无法访问
     - 没有查到异常请求,和特殊的错误日志,继续排查
  * 研究docker
### 2017/10/16
  * **更新代码**
     主站  安排制作一个高峰论坛页面
  *  ST社区sendy用户筛选打开邮件用户
  *  配合刘卓调试sendy邮件测试
  *  检查stepfpga测试环境数据库问题
      - 数据库表有损坏,innodb_force_recovery=1设置为1启动,并修复

***
### 2017/10/13
  * 排查sendy发送邮件问题,打印log
     - PHPMailer Object ( [Multithread] => [CampaignID] => 0 [SubscriberID] => 0 [Timezone] => Asia/Shanghai [SendRate] => 0 [IsAutoresponder] => [Version] => 5.2.22 [Priority] => [CharSet] => UTF-8 [ContentType] => text/html [Encoding] => 8bit [ErrorInfo] => [From] => noreply@eefocusmail.com [FromName] => 与非网 [Sender] => [ReturnPath] => [Subject] => ceshi222 [Body] =>ceshi222
[AltBody] => [Ical] => [MIMEBody:protected] => [MIMEHeader:protected] => [mailHeader:protected] => [WordWrap] => 0 [Mailer] => smtp [Sendmail] => /usr/sbin/sendmail [UseSendmailOptions] => 1 [PluginDir] => [ConfirmReadingTo] => [Hostname] => [MessageID] => [MessageDate] => [Host] => 114.112.79.138 [Port] => 25 [Helo] => [SMTPSecure] => ssl [SMTPAutoTLS] => [SMTPAuth] => 1 [SMTPOptions] => Array ( ) [Username] => noreply [Password] => ******** [AuthType] => [Realm] => [Workstation] => [Timeout] => 300 [SMTPDebug] => 3 [Debugoutput] => echo [SMTPKeepAlive] => [SingleTo] => [SingleToArray] => Array ( ) [do_verp] => [AllowEmpty] => [LE] => [DKIM_selector] => phpmailer [DKIM_identity] => [DKIM_passphrase] => [DKIM_domain] => [DKIM_private] => [DKIM_private_string] => [action_function] => [XMailer] => [smtp:protected] => [to:protected] => Array ( [0] => Array ( [0] => lupeng@eefocus.com [1] => ) ) [cc:protected] => Array ( ) [bcc:protected] => Array ( ) [ReplyTo:protected] => Array ( [noreply@eefocusmail.com] => Array ( [0] => noreply@eefocusmail.com [1] => 与非网 ) ) [all_recipients:protected] => Array ( [lupeng@eefocus.com] => 1 ) [RecipientsQueue:protected] => Array ( ) [ReplyToQueue:protected] => Array ( ) [attachment:protected] => Array ( ) [CustomHeader:protected] => Array ( [0] => Array ( [0] => List-Unsubscribe [1] => ) ) [lastMessageID:protected] => [message_type:protected] => [boundary:protected] => Array ( ) [language:protected] => Array ( ) [error_count:protected] => 0 [sign_cert_file:protected] => [sign_key_file:protected] => [sign_extracerts_file:protected] => [sign_key_pass:protected] => [exceptions:protected] => [uniqueid:protected] => [amazonses_object:PHPMailer:private] => [amazonses_use_destinations:PHPMailer:private] => 1 [amazonses_use_source:PHPMailer:private] => 1 [amazonses_use_names:PHPMailer:private] => 1 [amazonses_debug:PHPMailer:private] => ) 2017-10-13 08:50:25	Connection: opening to ssl://114.112.79.138:25, timeout=300, options=array ( ) 2017-10-13 08:50:25	Connection: Failed to connect to server. Error number 2. "Error notice: stream_socket_client(): SSL operation failed with code 1. OpenSSL Error messages: error:140770FC:SSL routines:SSL23_GET_SERVER_HELLO:unknown protocol 2017-10-13 08:50:25	Connection: Failed to connect to server. Error number 2. "Error notice: stream_socket_client(): Failed to enable crypto 2017-10-13 08:50:25 Connection: Failed to connect to server. Error number 2. "Error notice: stream_socket_client(): unable to connect to ssl://114.112.79.138:25 (Unknown error) 2017-10-13 08:50:25	SMTP ERROR: Failed to connect to server: (0) 2017-10-13 08:50:25 SMTP connect() failed. 
    - 用户验证不通过,对比旧版sendy并没有走ssl认证,同样改新版不走ssl验证,测试可以发出邮件
  * **更新代码**
     * 主站 泰克新示波器的申请试用新需求更改 
  * 郑文娜电脑网络问题
      - 更换网络接口,加hub 
### 2017/10/12
  * **更新代码**
     * 主站 ADI读书活动调查表单修改
     * 主站 制作一个高峰论坛页面
     * 主站 2017 Mouser 大赛页面制作文案
  * 研究docker技术
  * 协助sendy邮件发送问题
### 2017/10/11
  * 筛选 EDM邮件用户中没有打开邮件的用户,并处理数据不一致问题
     - 因sendy后台用户组设置有问题,导致部分数据匹配不上,
  * 修复测试人员远程连接服务器浏览器打开不一致问题
     - 因为显示器的原因导致分辨率不一致,因内网问题,不能很好显示,降低连接远程会话的颜色深度
  * 修理季杨燕电脑,安装刘雷电脑
  * **更新代码**
     * 社区  树莓派表单修改
     * 主站  高峰论坛更新
     * 主站  制作一个高峰论坛页面
### 2017/10/10
  * **更新代码**
     * 主站 更新内容为硬来文章详情页替换分享插件
     * 文章  主站作者列表页制作
     * eeboard  2017贸泽电子线下研讨会（南京站）报名页面制作需求
     * moore8  更新内容为硬来文章详情页替换分享插件
  * 例会
  * 处理测试环境eeboard 504问题
     - 数据库内存使用满,重启数据库
  * 处理主站测试环境  服务没有启动
  * 更新索引
  * 查找老的社区tmtext.eefocus.com

***
#### 2017/09/30
   * **更新代码**
       * 主站 泰克新示波器的申请试用新需求更改
       * 主站  2017 Mouser 大赛页面制作文案
   * 排查爱板网服务器压力增大原因
#### 2017/09/29
   * **更新代码**  
       * cirmall 限制并压缩了线上传输的图片的大
       * 主站 主站博客BUG修改及需求更新
   * 主站底部链接失效
      - 加入高防IP,有些nginx  代理变量取值发生变化
   * 处理爱板网压力突然增大
#### 2017/09/28
   * **相关工作**
       * **更新代码**
           * 主站 泰克新示波器的申请试用新需求更改 
           * eeboard/经验  爱板经验首页幻灯片滑动效果
           * 文章    移动端广告位
      * DDOS解决方案,过程以后在再补
          - 使用高防以后nginx层的IP限制失效,修复
      * center.eefocus.com，设定有些页面只能公司访问，由于用了$remote_addr，读到了高防，尝试换成$http_x_forwarded_for。
      * url.eefocus.com，照着center的逻辑加在了url里。
#### 2017/09/27
   * **相关工作**
       * **更新代码**
           * eeboard 树莓派3大赛活动介绍
           * cirmall 电路城电路详情页关联广告修改
           * article 文章更新
      * 替换线上文件
      * 研究高防IP处理方案
#### 2017/09/26
   * **相关工作**
       * **更新代码**
           * moore8 leads表单带notification部分模板上线
           * 主站   leads表单带notification部分模板上线
           * jingyan.eeboard.com 爱板经验首页幻灯片滑动效果
           * eeboard 万人FPGA大赛活动页面制作
           * account sso  登陆注册页面头部新增小脚丫链接
       * 替换线上文件
       * cirmall数据日志统计结果更改
       * 因DDOS攻击  排查线上环境配置监控
       * 线上sso更新脚本错误更改
       * 员工电脑不能上网
           - 翻墙导致代理问题
 
#### 2017/09/25
   * **相关工作**
     * 早上技术部例会
     * 帮助前端查看sso  github上代码
     * 替换线下eeboard文件
     * 统计ciramll日志数据
     * 修理打印机,更换齐雪媛电脑及安装系统
#### 2017/09/22
   * **相关工作**
      * **更新代码**
           * eeboard 树莓派3大赛活动介绍
           * bom2buy 为避免老后台操作影响新后台，关闭订单状态更改接口，对订单的操作请使用新后台操作。报价可以继续延用老后台
           * eeboard 2017贸泽电子线下研讨会（南京站）报名页面制作需求
        * 替换eeboard线上文件
        * 配置开发环境 account.eefocus.com sso.eefocus.com
#### 2017/09/21
   * **相关工作**
       * **更新代码**
            * eefocus 资源中心注册表单问题
       * 更新d5索引
       * 排查search.eefocus.com问题
            - curl无法连接阿里去,可以ping通 刷新路由表发现可以访问,不确定是不是路由问题
       * 排查eeboard慢查询
           - 已提交给季星宇处理
       * 统计七牛上cirmall日志信息
#### 2017/09/20
   * **相关工作**
        * **更新代码**
            * eeboard/bbs  爱板改头像问题 
            * eeboard  2017贸泽电子线下研讨会（南京站）报名页面
            * cirmall 电路城电路详情页关联广告修改
            * jingyan  爱板文章关联推荐阅读  PC端+移动端样式优化改版
            * eeboard 2017贸泽电子线下研讨会（南京站）报名页面制作需求
        * 配合刘卓更改eeboard/bbs代码
        * 处理测试环境account无法访问
           - 服务没有启动
        * 筛选线上cirmall三个月上传下载访问日志

#### 2017/09/19
   * **相关工作**
       * **更新代码**
            * eeboard 爱板文章关联推荐阅读  PC端+移动端样式优化改版
            * jingyan 爱板文章关联推荐阅读  PC端+移动端样式优化改版
            * 主站
       *  cirmall新用户数据导出
       * 排查yanzhouren.org 无法访问
          - apache程序僵尸进程太多,重启
       * 排查社区load突然变高
          - 发现stmcu社区导致load值变高,继续排查
       * 郑文娜电脑更换固态硬盘,并安装操作系统
#### 2017/09/18
   * **相关工作**
       * **更新代码**
           * eeboard 2017Mouser线下研讨会（深圳站）报名页面
           * article 与非文章频道新增小脚丫链接
           * eeboard 爱板头部新增小脚丫链接
           * 爱板经验头部新增小脚丫链接
           * 主站 与非主站头部新增小脚丫链接
           * 主站  2017 Mouser 大赛
      * 因为跳电原因有多台虚拟机文件系统出错,进行修复
         - fsck.ext3 -y 磁盘
      * 因为导致测试环境经验有问题,排查发现eeboard也有问题,发现经验调用爱板api很卡,
         - 虚拟机本身也有问题,重启虚拟机问题得以解决

#### 2017/09/15
   * **相关工作**
       * **更新代码**
           * cirmall论坛 头部添加小脚丫
           * cirmall 头部添加小脚丫
           * eeboard/bbs 爱板登录bug
           * 社区   将小脚丫网站加入网站头部站群
           * 主站 2017Mouser大赛移动端
      * 配合刘卓更改account文件
      * 调整线上moore8防火墙规则 增加www.sendcloud.net通行规则
      * 配合吕怀舒更改测试环境权限
      * 查找线上112可疑木马
          - 没有查找可疑程序运行日志

#### 2017/09/14
   * **相关工作**
       * **更新代码**
            * eeboard  2017Mouser线下研讨会（深圳站）报名页面
            * 主站  leads相关模板修改
            * moore8 leads相关模板修改
            * 主站  2017Mouser大赛需求修改及功能优化 
       * nagios 配置用户注册邮件发送失败监测
            - 半小时监测一次,利用脚本获取数据库指定值,如果符合发送失败条件发送报警邮件
       * 配合管中更改bbs.cirmall.com数据库
       * 给综合管理部安装新电脑
#### 2017/09/13
   * **相关工作**
        * 写nagios扩展脚本监测account注册用户是否发送邮失败  
             - nagios 30分钟检测一次服务
        * 配合刘卓删除eeboard数据库数据
        * 21测试环境用户权限更改
        * 配合管中更改bbs.cirmall.com 数据库数据


#### 2017/09/12
* **相关工作**  
    * **更新代码**  
        * 主站 泰克新示波器的申请试用新需求更改 代码更新
        * 主站 2017 Mouser 大赛  代码更新  
        * 文章 与非网主站自适应问题 更新
        * OpenHW社区页面设计 更新代码
        * d5代码更新
     * 配合 杨涛 刘卓 赵蜜更换线上文件
     * 根据条件备份molib数据库表,并执行数据表的更改
     * 编写测试环境let's encrypt DNS方式部署的脚本,并测试,结果可以使用,放在任务列表里测试
     * 处理赵碧莹电脑上网慢
        - 因为翻墙原因导致
 
#### 2017/09/11
   * **相关工作**
       * **更新代码**
           * 更新爱板商城后台bug修复代码
           * 更新 2017Mouser线下研讨会（深圳站）报名页面 (eeboard)
        * 研究let's encrypt DNS方式部署
        * 边彦青电脑系统更新失败 进行还原
        * 打印机脱机处理
            - 因打印程序出错,取消打印机中打印任务
#### 2017/09/08
   * **相关工作**
     * **更新代码**
         * 更新社区OpenHW社区底部联系人信息变动
         * 更新www.openhw.org 
         * 更新eeboard代码 mouser深圳北京内容修改
         * 更新bbs.cirmall.com  部分用户无法登录论坛的问题
      * d5测试环境pdf元器脚本修改
         - 因为袁文斌交接原因,原因脚本已经找不到,补写一份脚本
      * 研究自动化技术


#### 2017/09/07
   * **相关工作**
        * **更新代码**
            * 更新d5代码
        * 导出线上molib sf_ref_design数据库数据
        * 处理测试环境 经验eeboard代码无法更新
            - 因赵蜜之前手工增加几个测试文件,并没有提交到github上,经确认文件临时使用,清理几个测试文件
        * 搭建openhw测试环境的samba服务器,并根据吕怀舒要求上传一些文件用于下载测试
        * 配合刘卓更改主站线上代码文件
        * 安装UI 前端电脑内存条

#### 2017/09/06
* **相关工作**
    * **更新代码**
        * eeboard 2017Mouser线下研讨会（深圳站）报名页面 上线
        * d5 上线
    * 配合刘卓更新主站线上代码 
    * 研究ssl证书多域名使用一个证书
        - 域名要指定根目录,并且let's encrypt要写入相应的文件以验证
    * 清理d5 memcache
    * 处理37 开发环境smb不能使用
        - 重启服务
    * **电脑**
        * 安装齐雪媛电脑
        * 厂商送电脑,并处理旧电脑

#### 2017/09/05
* **相关工作**
    * 处理d5元器件pdf上传问题
       - 因上传由原来单个文件,现在变成一个zip压缩包,相应更改脚本上传配置,并给袁文斌安装xftp用于上传文件
    * 处理account.eefocus.com注册用户发不出邮件
       - dnspod中mx记录 不知什么原因停用,导到sendcloud锁定帐号 ,启用mx记录即可
    * **更新代码**
        * 更新d5 (将小脚Y网站加入网站头部)
        * 更新moore8 (将小脚Y网站加入网站头部)
        * eeboard (mouser北京站新增赞助商ADI)
    * **处理电脑**
       * 维修洋洪云电脑网卡丢失问题
           - 主板上有禁电,采用放电方法
       * 安装hub
       * 郑文娜电脑性能检测,找出瓶颈,并筛选固态硬盘及型号
#### 2017/09/04
* **相关工作**
    * **更新代码**
        - 主站   增加了区块缓存的支持
    * 更新D5索引
    * 处理360警告 eeboard有漏洞信息
       - 跨站脚本攻击漏洞 已请刘卓处理
       - ssl/TSL  误报
    * 处理d5器上传问题
       - 因袁文斌与离职员工交接不清楚
    * 处理cirmall开发环境504
       - 代码报错导致504 ,已请殷管中解决
    * 申请购买hub
    * 为UI 更换新买来的扩展内存条
#### 2017/09/01
* **相关工作**  
    * **更新代码**  
        - 爱板网 万人FPGA大赛活动页面
        - 主站泰克新示波器的申请试用新需求更改 上线
        - 社区代码
    * 统计技术部新购买内存条
    * 更改moore8 d5 cirmall 主站测试环境分支代码
    * 给新进员工安装电脑
    * 排查爱板网论坛开发环境无法访问问题
        - MySQL提示  Errno:1142 错误
     

#### 2017/08/31
* **相关工作**
    * 完善新文章服务器安全,防火墙,日志备份,用户权限控制
    * 统计与非网所有社区名单,包含个人社区
    * 更新爱板网移动端bug 代码上线
    * 恢复爱板网测试环境的错误代码到正确版本
    * 更新线上d5索引
    * 新安装新来同事电脑

#### 2017/08/30
* **相关工作**
    * 更新moore8 表单手机号验证添加17/14开头，移动新号推出17,14开头号码，所以表单验证要添加这两个号码验证代码
    * 更新爱板网 2017Mouser线下研讨会（北京站）代码 
    * 更改爱板网线上代码
    * 研究mac系统打印机黑白打印
       - 之前研究的mac版本不适用同事的mac版本的系统
    * 检查线上131服务器,是否有项目在使用
       - 131服务器并无站点使用,因之前web服务权限较高,可能会有一些木马残留,所以停止131服务器运行,腾出空间,以供新服务器使用
    * 克隆虚拟机,并配置新服务器
       - 线上主站文章系统新增加一台服务器,并配置成功上线运行

#### 2017/08/29
* **相关工作**
    * 复查爱板网 access.log  error.log  mysqlbinlog 
       - 没有发现什么有问题的请求和操作
    * 排查cirmall 间歇性无法访问 502 
       - 数据库连接数过多,调整最大连接数 10000
       - 等待时间由120S改成60S
       - 发现cirmall的访问量莫名地大，每分钟约2000个请求，看了下单个页面的请求数比较多，没什么问题。
    * 更新线上爱板网关于 **2017Mouser线下研讨会（北京站）报名页面** 代码 
    * 配合刘卓替换线上主站一些代码文件
    * 刷新线上d5广告索引 
    * 记录免费ssl证书操作流程 [SSL证书获取流程](https://github.com/eefocus/DevOps/wiki/Let%27s-Encrypt%E5%85%8D%E8%B4%B9ssl%E8%AF%81%E4%B9%A6)
    * 员工离职回收电脑
    * 为测试人员找回win10测试环境
       - 长时间不使用导致无法连接到win10


#### 2017/08/28
* **相关工作**
    * 排查爱板网  apache  access.log error.log   mysqlbinlog  
    * 填写事故报告  
    * 筛选mail.eefocus.com 发送错误日志,及失败原因代码
    * 给员工安装office2013软件   
    * 更新线上代码 
    * 配合测试人员测试线下测试环境    
    * 更改EEboard相应代码   

#### 2017/08/25
* **相关工作**   
    *  更新eeboard cirmall 主站代码。  
    *  研究证书并测试线上d5 证书．  
    *  导主站　文章数据库到线下测试环境
    *  处理192.168.0.211硬盘使用超过97%  
    *  更改财务开票电脑,及打印机
    

    
 