* 安装 vsftpd
```
sudo apt-get update
sudo apt-get install vsftpd
```
* 修改配置 /etc/vsftpd.conf
```
write_enable=YES
local_umask=022
chroot_local_user=YES
allow_writeable_chroot=YES

» Add the following lines to enable passive mode.
pasv_enable=Yes
pasv_min_port=40000
pasv_max_port=40100

sudo service vsftpd restart
```
* 新建用户和组
```
sudo useradd -m john -s /usr/sbin/nologin
sudo passwd john

Allow login access for nologin shell . Open /etc/shells and add the following line at the end.
/usr/sbin/nologin
```

* sftp 配置
```
安装openssh
sudo apt-get install openssh-server

Create a new group ftpaccess for FTP users.
sudo groupadd ftpaccess
```
* 修改/etc/ssh/sshd_config
```
注释掉这行
# Subsystem sftp /usr/lib/openssh/sftp-server

最后添加
Subsystem sftp internal-sftp
Match group ftpaccess
ChrootDirectory %h
X11Forwarding no
AllowTcpForwarding no
ForceCommand internal-sftp

sudo service ssh restart
```
* 新建组里用户
```
sudo useradd -m john -g ftpaccess -s /usr/sbin/nologin
sudo passwd john
sudo chown root /home/john
sudo mkdir /home/john/www
sudo chown john:ftpaccess /home/john/www

注：可以指定用户的home目录，然后只要home目录root权限，然后在home目录内新建一个文件夹归属该用户就行。
```