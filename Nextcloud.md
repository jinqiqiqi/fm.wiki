[工具配置](工具配置) ▶ [Nextcloud](Nextcloud)

### NextCloud服务

##### 服务相关信息
- 域名[<sup>[1]</sup>](#1)：`http://f.eefocus.qa/` (**暂定**)[<sup>[2]</sup>](#2)
- 管理账号: `root`
- 账号密码: `rootpassword`

##### 客户端程序
- Desktop Clients
  - [Windows 🔗](https://download.nextcloud.com/desktop/releases/Windows/Nextcloud-2.3.3.1-setup.exe)
  - [MacOS 🔗](https://download.nextcloud.com/desktop/releases/Mac/Installer/Nextcloud-2.3.3.84.pkg)
  - [Linux 🔗](https://download.nextcloud.com/desktop/releases/Linux/Nextcloud-2.3.3-x86_64.AppImage)
- Mobile Clients
  - [Android 🔗](https://f-droid.org/packages/com.nextcloud.client/)
  - [iOS 🔗](https://itunes.apple.com/us/app/nextcloud/id1125420102?mt=8)

----
    本服务目前以Docker方式运行在内网`192.68.0.201`上。


----


<a name="1" id="1">[1]</a>: 域名及管理账号中所包含的域名，是暂定域名。考虑到后期可能需要将服务开放，能够接受公网访问，可能需要对域名再进行调整。

<a name="2" id="2">[2]</a>: 目前*.eefocus.qa的域名没有在公网进行解析，如果需要通过域名访问本服务，请配置本机的hosts文件或者添加192.168.0.201作为本机的域名服务器才能生效。
