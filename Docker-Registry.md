[工具配置](工具配置) ▶ [Docker-Registry](Docker-Registry)

### Docker Registry服务

##### 服务相关信息
- 域名[<sup>[1]</sup>](#1)：`http://h.eefocus.qa/` (**暂定**)[<sup>[2]</sup>](#2)
- 登录方式： docker login h.eefocus.qa
- 登录账号: `ek`
- 登录密码: `ek`

##### 关于docker证书问题

如果通过上述方式登录出现如下问题：

> Error response from daemon: Get `https://h.eefocus.qa/v2/: x509`: certificate signed by unknown authority

方法一（`实测有效`）：
  1. 从[这里](http://f.eefocus.qa/s/K9WY6XerPAoQXfc)下载证书
  2. **copy** 到`/etc/docker/certs.d/<domain>/`目录下面，即：`/etc/docker/certs.d/h.eefocus.qa/ca.crt`
  3. 重启客户端`docker`服务，再尝试`docker login h.eefocus.qa`

方法二(`未实测`)：
  1. vim `/usr/lib/systemd/system/docker.service`
  2. 启动行添加`--insecure-registry` `<domain>:<port>`参数
  3. `systemctl daemon-reload`
  4. `systemctl restart docker`

----
> 本服务目前以Docker方式运行在内网`192.68.0.201`上。


----


<a name="1" id="1">[1]</a>: 域名及管理账号中所包含的域名，是暂定域名。考虑到后期可能需要将服务开放，能够接受公网访问，可能需要对域名再进行调整。

<a name="2" id="2">[2]</a>: 目前*.eefocus.qa的域名没有在公网进行解析，如果需要通过域名访问本服务，请配置本机的hosts文件或者添加192.168.0.201作为本机的域名服务器才能生效。
