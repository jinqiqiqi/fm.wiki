**[< 返回成员列表](Members)**

#### 2018/01/18
* sendy的subscribers列表打开慢
    * 发现有慢查询
    ```
    SELECT timestamp FROM subscribers WHERE timestamp <= 1508351798 AND list = 1260 AND unsubscribed=0 AND bounced = 0 AND complaint = 0 AND confirmed = 1;
    ```
    * 发现用了索引，但是不是最佳索引，尝试analyze table，没有效果
    * 强制使用某个索引能优化很多
    ```
    mysql> SELECT timestamp FROM subscribers use index (s_list) WHERE timestamp <= 1508351798 AND list = 1260 AND 
    unsubscribed=0 AND bounced = 0 AND complaint = 0 AND confirmed = 1;
    Empty set (0.08 sec)

    mysql> SELECT timestamp FROM subscribers  WHERE timestamp <= 1508351798 AND list = 1260 AND unsubscribed=0 AND bounced 
    = 0 AND complaint = 0 AND confirmed = 1;
    Empty set (10.08 sec)
    ```
    * 无法让mysql自动走这个index，在代码中添加了这个use index，页面可以打开了，但是还是不快，需要继续优化
    * 发现还有一句count也慢，加了use index。
* bom2buy的fcl-search依然有些时候digikey和mouser不返回
    * 上次加了延迟，并且platform更新了代码，现在稍微稳定点，但是达不到100%
    * 会出问题的请求：
    ```
    curl "http://ilb:4080/v1/fcl-search?part=RCLAMP0524PATCT&distributorIds=1588&ip=180.108.227.50&userAgent=Mozilla/5.0%20(Macintosh;%20Intel%20Mac%20OS%20X%2010_12_1)%20AppleWebKit/537.36%20(KHTML,%20like%20Gecko)%20Chrome/63.0.3239.132%20Safari/537.36&h_crc=16e359cb-da56-4378-abe6-6b19b94c0688&site=bom2buy&country=chn&itemIdSearch=true&tinyUrl=false&softWaitTime=3000&hardWaitTime=5000&apiKey=kt7fQq7LELUvF7aYn3K2"
    ```
    这个有时候会返回空值
 


#### 2018/01/17
* 有人反映bom2buy无法访问
    * 显示是error，应该是直接走到了error页面，默认的50x.html
    * 开始排查，发现日志只有nginx log，直接502，没有走到node。
    * node端没有错误，nginx也没有显示错误，感觉像缓存了这个用户的请求。
    * 让用户删除缓存尝试，无用。
    * 让用户删除cookie尝试，未回复。
* 发现有时候爱板主页会显示移动端页面，跟上次看到的相反
    * 说明有些移动端的UA被识别做了pc，然后pc端缓存了移动页面
    * 需要更改varnish判断移动端还是pc端的逻辑。
    * 不缓存主页

#### 2018/01/16
* 发现移动端打开是pc端页面
    * 应该是打开了缓存的页面
    * 缓存的时候需要分开pc端和移动端
    * 还需要细分爬虫+pc 爬虫+mobile 普通+pc 普通+mobile
* eeboard目前趋于稳定
    * 检查百度抓取的相关信息
* 全站搜索删除垃圾内容
    * 记得以前做过，但是好像没有给blog启用
    * 检查blog的代码，发现有小bug
    * 修改bug，手动删除已经存在的垃圾blog，加上定时任务。

#### 2018/01/15
* 继续查eeboard
    * 这是前几天后台操作日志和服务器load对比
    ![](http://ourn452f7.bkt.clouddn.com/eeb-admin.png)
    ![](https://s3.amazonaws.com/uploads.hipchat.com/9506/1415787/ILzOdaMMXk0DZZr/upload.png)
    * 发现周末压力也很高，非常奇怪，因为看了下周末后台操作并不多。发现
    * 今天目前为止还ok，不知道是不是因为禁用了baidu-sitemap插件，再观察看看。
    * 发现百度爬虫的分布也跟load图比较接近，现在加了缓存，看看是否有效。
    ![](http://ourn452f7.bkt.clouddn.com/eeb-baidu.png)
    ![](http://ourn452f7.bkt.clouddn.com/eeb-load2.png)
    * 将baidu的缓存和其他缓存分开，百度的ttl 2天，其他5min
        * 具体实现方式已更新到 [[Varnish缓存服务配置]]

#### 2018/01/12
* eeboard实在太卡
    * 考虑加varnish,在外面走一层缓存，然后进apache
    * 测试环境配置varnish，测试
    * 上线varnish，未登录用户速度飞快。
* eeboard还是很卡
    * 发现每次后台操作会导致cpu压力大，尝试关闭wp-super-cache，看看是否是插件清了缓存。
    * 关闭了super-cache，看看情况，发现后台操作还是卡。
    * 查了下有人说是baidu的sitemap插件，下周会尝试关闭以后观察。
* 想办法让eeboard不卡
    * [[Varnish缓存服务配置]]
    * 还需要调整一下配置，根据不同文件设置不用的ttl
    * 然后可能有些地方需要强制purge缓存。

#### 2018/01/11
* bom2buy的partsapi的问题
    * 访问美国服务器正常返回数据，但是访问国内服务器返回404
    * 怀疑是国内服务器没有配置好，查看java服务的配置，发现zookeper配置的国外服务器，调整回国内，两台都顺利启动。
    * 但是还是返回404，查看日志，发现两种不同的请求：partsio如果发到load balancer上 请求是 xxxx/v1/xxxx，然后loadbalancer会转成 xxx/solr/partsio/xxx，直接发送到服务商不走lb是发送的xxx/solr/partsio/xxx
    * 目前问题是我们国内服务器没有设置这个rewrite
    * 加上rewrite，修复。


#### 2018/01/10
* eeboard文章点击重置问题
    * 加了一下log，基本可以确定，是在服务器压力高的时候，从缓存和数据库都没有取出数据，然后这种情况代码里默认点击数是0，然后重置，写入数据库。
    * 压力高的问题暂时还在排查，是否可以想办法修改一下逻辑，判断取得的meta到底是空值还是0，如果是空值说明报错，throw一个exception之类的，不更新数据库。
    * 给140加了个定时任务，每20秒执行以下netstat，然后排序连接的ip，想看看高压力下是不是跟缓存服务器交互最多。
* PI广告点击Gap
    * gap无法填补
    * 根据我们的ga观察跟我们的短地址点击对比，差不多，说明大部分还是网络原因，他们服务器在美国，可以理解。
    * 应该是他们网站没打开就被关闭了。
* bom2buy suggestion api无法获取数据的问题
    * 发现suggestion内部还是调用了fcapi
    * fcapi内部调用了parts-lookup的服务，用来获取相关的起见名称，这个服务返回空值，问题出在这里。
    * 判断可能是数据缺失，进/var/cache/parts-lookup里看，发现parts文件比lax服务器小很多
    * 尝试从美国服务器拉过来，但是速度太慢，决定先下载到本地，然后传到boluu服务器上。
    * 花了好几个小时，搞定，测试能获得数据了。

#### 2018/01/09
* 文章抓取停住了
    * 发现laoyaba挂了
    * 把禁用的几个ofweek开启
* 发现添加的文章页的监测代码影响了功能
    * onclick覆盖了之前的onclick
    * 因为只需要加pi widget的监测代码，所以打算还是在onload里
    * 先getElementsByClassName然后再加onclick，后台代码位置: 
    main.eefocus.com/admin -> 系统 -> 设置
    engine.eefocus.com/admin -> 系统 -> 设置
* bom2buy定时发送email脚本更新

#### 2018/01/08
* 尝试在主站短链接上加GA监测代码
    * window.onload然后搜索全部a，加上onclick
    * 发现这样如果网站没载完就点击 会无效
    * 还是得改代码，在模板里改？目前还是加在了网页载入完毕之后，因为那个短链接在最下面。
* bom2buy阿里云oss内容迁移
    * 原来的内容要迁移到bom2buy的账号的bucket里
    * 发现oss客户端很不友好，无法按时间排序
    * 一页只显示100个，要一页一页啦，效率太低，咨询了阿里云，目前无回音。

#### 2018/01/05
* bom2buy上线
    * 发现上线后功能缺失
    * 发现有些commit没有被merge进部署分支
    * merge后重新部署
* admaster广告适配
    * 根据运营说，他们会提供两个链接，一个是landing page一个是tracking pixel
    * 这么看来其实跟admaster关系不大，我们放一个图，然后clickurl设置一下，把tracking pixel放到advanced里面的附加代码
    * 可以跟他们进行一下测试，看看是否可以监测到
* bom2buy的部件搜索一直有内容丢失
    * 发现是第三方（digikey，mouser等）的api会有时候超时，一超时就放进我们自己的进黑名单
    * 尝试传入参数，但是还是会有短暂缺失。
    * 研究黑名单部分相关逻辑，发现参数似乎无法越过黑名单，继续测试。

#### 2018/01/04
* 被告知有未备案的网站导致端口被封
    * 但是没有说是哪个网站
    * 又被告知66ip恢复了
    * 运行脚本把dns从124改回66
* bom2buy上传pdf相关
    * 在灵动账号下新建oss bucket，提供key给开发
    * 帮助开发完成关于signagure相关，因为bucket是私有，读也是需要权限的
* PI广告GA数据和短链接统计GAP大
    * 询问运营有没有其他客户的GA数据和短链接数据，作对比，被告知没有。
    * 询问运营有没有我们内部的GA数据和短链接数据，作对比，被告知没有。
    * 询问运营为何觉得GAP大，被告知肉眼观察得出结论，以前有些客户没那么大，但是没有记录数据。
    * 目前来看Gap确实挺大，但是原因不太好查。
    * 据运营说GA的session和短链接的gap差不多在30%左右，现在接近70%，之前爱板也有类似问题。

#### 2018/01/03
* linear域名变更
    * 所有linear的域名都换成adi.eefocus.com
    * 修改sso部分，发现adi是以前用过的域名，导致一些登录问题，把sso中旧的内容注释掉就好了。
* 关于获取广告点击geo location的相关事宜
* 爱板文章点击问题重现，加日志观察。
* 所有网站都挂了，发现80端口被封，立刻修改dns转移到124，据mike说有未备案网站，但是我们扫了一遍没有发现，等他们提供具体信息。

#### 2018/01/02
* bom2buy导出pdf图片不显示
    * 原因是国内服务器edge router里的NAT我们无法控制，导致服务器无法通过外网访问自身静态文件
    * 尝试修改路径，无法完成任务。
    * 加到阿里云cdn，可以。
* openhw社区无法登陆
    * 发现时inode占满
    * 删除一下inode
* 网站流量激增
    * 发现linear社区主页有7-8张1M大小的图片
    * 尝试压缩图片以后替换原来的
    * 今天让社区运营测试一下，ok的话全部替换

#### 2017/12/29
忘了 一会儿补一下

#### 2017/12/28
* 大清早发现bom2buy挂了。。
    * 公网ip ping不通，无法ssh进入，问Mike，说没改什么
    * 无解，找leon，他可以登入，排除了一些可能性，最后发现需要Cheda登入edge router排查
    * 解决。具体原因暂时不提。
* bom2buy调用的fcapi里的一个获取汇率的功能失效
    * 访问美国服务器可以获得，但是本地不行
    * 汇率获取的api和fcapi是同一个api，只是参数不同，需要plaform排查。
    * 让曾新给汇率获取单独加了个config，目前只有汇率获取走美国服务器，其他还是本地。
* sendy访问缓慢
    * 经排查是谷歌字体拖慢了速度
    * 无法经常复现是因为网络环境不同
    * 将谷歌字体下载，放入本地服务器上，然后直接从服务器上读，因为总体大小不大，所以可行。亲测成功，sendy速度恢复。

#### 2017/12/27
* bom2buy国内服务器中文字体
    * 之前在美国服务器放了，但是不知道为什么没有一同移植过来
    * 这次比之前多一个字体，下载下来后放入/var/lib/bom2buy/.fonts
    * 测试成功
* 在teamdev部署自动发通知邮件
    * 需要python的virtualenv
    
    ```
    virtualenv sendmail

    ```
    * 发现需要有sudo权限的人装一个系统包，不然无法启用pg的python包，找了人帮忙
    * 在virtualenv里尝试运行脚本，成功，邮件收到。
* eeboard问题排查
    * 期初以为是和之前一样是和缓存，session有关
    * 但是经过长时间的log排查，发现上次遇到的相似问题并不是造成最近卡顿的主要原因。
    * 卢朋也发现strace出来并没有sesson的lock了
    * 排查方向错误
    * 重新思考问题

#### 2017/12/26
* eeboard拦路虎在safari无法关闭
    * 尝试复现，并不是每次成功
    * 发现过5-6秒后无法关闭，一开始可以，且只有eeboard safari才有问题，其他站，其他浏览器都没有问题。
    * 尝试改成alert(1)，onclick也没有执行。判断可能是onclick被覆盖？
    * 尝试将javascript调用放在href里，亲测成功。
    * 发现底部有个脚本每次都overwrite页面中所有的onclick，不想去改那个脚本怕造成其他影响，所以还是把关闭的js调用放在href里。
* 爱板经验频道点击量大于GA
    * 后台日志的点击数 = 所有点击数
    * 前台显示的点击数 = 所有点击数 - 两次访问间隔小于30秒的点击数(30秒内访问10次只算作一次) - 大型蜘蛛(百度谷歌360等)的访问
    * GA的Page View  = 所有点击数 - 大型蜘蛛(百度谷歌360等)的访问 - 小型蜘蛛的访问
    * 目前从日志里的ip分析来看，“小型蜘蛛的访问”占挺大一部分，但是除非自己建一个黑名单机制，不然这个没有太多办法监测。

#### 2017/12/25
* 上午开会
* eeboard问题排查
    * 根据截图发现跟上次是完全类似的情况：smart-watermark插件载入session的时候卡住
    * 上次的排查有日志记录，根据上次的排查过程重新走一遍，加日志，看看有没有什么线索
    * 关闭116的eeboard，目前只留140一台服务器，似乎比开两台还稳定。

#### 2017/12/22
* 上午请假
* bom2buy国内服务器问题排查
    * 部署完成过后主页打不开
    * 开启日志，发现报错，代码问题，转交开发。
    * 修复后部署，问题修复。
    * 这次出现了较长时间的宕机，因为之前没有回滚机制，回滚都是靠代码回滚。
    * 脚本里保存了一下上一次的代码，但是因为两次部署，覆盖了。。。现在保存前两次。
* H5广告点击会弹开两次
    * 发现是onclick里写了跳转
    * 去掉多余部分，亲测修复。

#### 2017/12/21
* bom2buy迁移准备，bug修复
    * 有些内部api调用错误，修复
    * 上传bom失败，据查是platform那边的api问题
    * 确认部署脚本完好
* 凌晨开始部署
    * lax先关闭
    * www的dns指向国内服务器
    * 数据库迁移
    * 上线
    * 测试基本功能
* 早上发现页面样式丢失，网站出问题
    * 发现后台缓存服务器权限被puppet修改
    * 修复后验证ok
    * 目前唯一的问题就是fcapi速度较慢，已经交由platform排查。

#### 2017/12/20
* H5广告投放，代码修改
    * linear需要投放h5广告，需要给广告做一些处理然后放进gg
    * 具体参见 wiki https://github.com/eefocus/DevOps/wiki/gg-html5-banner
    * 发现firefox会弹出两次，修改onClick
* bom2buy的阿里云监控服务器降配续费
    * 原先是10M，带宽调到2M
* bom2buy的cn服务器日志问题分析
    * 经查是因为forever 加了-s进入silent mode
    * 然后发现newrelic内部的module跟我们使用的有冲突，禁用了newrelic，不需要

#### 2017/12/19
* bom2buy的cn服务器开始完整测试
    * 需要佳慧帮助一起测试
    * 发现js载入时间较长
    * 马悦发现没有启用cache，修复，验证ok。
* 阿里云eefocus账户需要充值
    * 这次因为临时开了一个台bom2buy测试服务器，下个月可以不用续费。
    * 需要把旧的服务器转移到新的上，然后可能放在灵动的账号下。
* 北京那边发现无法登录
    * sso报403
    * 要来了他们的ip，排查发现ip被封
    * 解封，加入白名单。

#### 2017/12/18
* 移动端广告无法适配排查
    * legacy tag可以自适应，ins不行
    * 看代码，ins强制设定了大小，去除这部分。
    * 测试ok
* 研究bom2buy哪些可能需要移到国内
    * 厂商logo现在从media.findchips.com获取，需要移到国内服务器然后用media.bom2buy.com来访问本地静态文件，暂时不考虑使用第三方服务
    * analytics.supplyframe.cn
    

#### 2017/12/14
* bom2buy新增qa.hampoo域名
    * 需要在haproxy和nginx端添加允许
    * 修改部署脚本要在hampoo里compass
* eefocus所有网站速度慢分析
    * cacti显示流量激增
    * 所有网站都卡，应该是入口带宽不够
    * 这次在线人数并不多，排查原因。发现有个图片尺寸很大。
    * 这样可能大家载图片的时候占用了全部网速。
    * 用小图片替换了大图。

#### 2017/12/13
* 跟Equinix HK沟通
* 跟ChinaMobile HK沟通
* 跟ChinaUnicom HK沟通


#### 2017/12/12
* bom2buy上线
    * 涉及到数据库结构更新
    * 首先停掉所有bom2buy服务器，因为没有maintenance page，就直接让他503
    * 本地连上服务器数据库运行脚本
        * 听起来比较惊悚，这个可能要做限制。
        * 确实遇到了问题，因为本地连数据库速度比较慢，有一个很慢的操作会导致db的connection超时。
        * 换到noc上，jumpbox上尝试，也超时。
        * 最后直接在服务器数据库上尝试，成功，不容易。
* 