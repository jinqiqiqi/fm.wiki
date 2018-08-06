## 安装打印机
### 步骤
* 下载驱动 
	* http://www.konicaminolta.com.cn/business/support/driver/agreement.html
	* 输入型号 "c360" -> 点击 "搜索"
	* 选择自己的操作系统
	* 点击展开"打印机驱动程序“
	* 按照指示下载安装
* 在电脑上添加打印机
	* 系统偏好 -> 打印机和扫描仪
	* 点 "+"  -> 添加打印机
	![安装1](http://ourn452f7.bkt.clouddn.com/printermac.png)
	* 根据图中内容输入参数
	* 选择软件
	![安装2](https://user-images.githubusercontent.com/23627346/42253567-e5cae96e-7f74-11e8-9b14-cd825990ec55.png)
	* 选 KONICA MINOLTA C360 PS
	![安装3](https://user-images.githubusercontent.com/23627346/42253548-d0b7f724-7f74-11e8-8b19-6f8296fa7497.png)
	* 完成

	
### 设置黑白打印
* 打开打印界面 (文件 -> 打印)
* 点击份数与页数那个下拉菜单，选择 "图像品质"
![黑白1](http://ourn452f7.bkt.clouddn.com/heibai1.png)
* "颜色选择" 选 "Gary Scale"
![黑白2](http://ourn452f7.bkt.clouddn.com/heibai2.png)
* 点开 "预置" 下拉菜单，然后点击 "将当前设置存储为预置"。
![黑白3](http://ourn452f7.bkt.clouddn.com/heibai3.png)
* 保存这个设置，所以下次就默认是黑白打印了。
* 打印

### 设置单面/双面打印
* 打开打印界面 (文件 -> 打印)
* 点击份数与页数那个下拉菜单，选择 "排版"
![单双1](http://ourn452f7.bkt.clouddn.com/printer3.png)
* 找到打印方式，选择单面或者双面
![单双2](http://ourn452f7.bkt.clouddn.com/printer4.png)
* 点开 "预置" 下拉菜单，然后点击 "将当前设置存储为预置"。
* 保存这个设置，所以下次就默认是单面/双面打印了。
* 打印

### 设置扫描
#### MACOS 10.12或以下
* 在本地新建一个文件夹用于存储扫描仪传来的文件
* 系统偏好 -》共享 -》文件共享 -》“+” 添加刚才新建的文件夹 确保自己用户是读写权限 其他权限无关 -》选项-》打开afp -》保存
  ![扫描1](http://ourn452f7.bkt.clouddn.com/scan1.png)
  ![扫描2](http://ourn452f7.bkt.clouddn.com/scan2.png)
* 打开terminal 输入 sudo -s launchctl load -w /System/Library/LaunchDaemons/ftp.plist 回车
* 进入路由器界面配置本机静态ip 添加端口转发 21到21 ip是本机的ip
* 如果路由器本身没有配置静态ip 给路由器绑定一个静态ip
* 进入192.168.0.65 添加扫描用户 账号密码是mac的登陆账号和密码 类型ftp

#### MACOS 10.13以上
* 10.12的步骤不适用，请根据以下步骤操作。
* 这版本移除了原生的FTP支持，需要另外下一个FTP程序开启FTP服务
* 找运维要一下这个软件，装好，开启
  ![扫描3](http://ourn452f7.bkt.clouddn.com/scan3.png)
* 然后在软件里的Account部分添加一个新用户和密码。
* 进入路由器界面配置本机静态ip 添加端口转发 21到21 ip是本机的ip
* 进入192.168.0.65 添加扫描用户，类型ftp，账号密码是刚刚在FTP软件里设置的账号密码。
![image](https://user-images.githubusercontent.com/23627346/43701956-fd8308e6-990c-11e8-8e61-70013f637f93.png)
![image](https://user-images.githubusercontent.com/23627346/43701970-0e54f2a6-990d-11e8-950a-0a8e0e8068db.png)
![image](https://user-images.githubusercontent.com/23627346/43702006-2fa5518a-990d-11e8-9d82-69678b7b8a1c.png)
* 注意：这时候打印机端的路径配置需要设置成 / 。这样文件才能顺利地扫描进在FTP软件里设定的文件夹下。