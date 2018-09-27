### 安装
软件下载地址ftp://ftp.altera.com/outgoing/release/  

破解软件 ModelSim6_5_KeyGen.rar  

安装解压缩软件 yum install ncompress  

yum install ncurses-libs-5.7-4.20090207.el6.i686.rpm  

tar xf 91_modelsim_ae_linux.tar  

cd modelsim_ae  

./install  

选择LINUX安装环境  

### 破解  

在windows 下安装相对应的版本,用windows下破解 把windows主机及mac地址修改与所要安装的linux主机的主机名与mac地址相一致  

将ModelSim65KeyGen.rar解压将MentorKG.exe复制到windows下安装的目录中,双击运行生成的LICENSE.TXT 复制到LINUX下相对应的目录/usr/local/altera9.1/modelsim_ae/  

导出路径 export LM_LICENSE_FILE=/usr/local/altera9.1/modelsim_ae/LICENSE.TXT  

export PATH=$PATH:/usr/local/altera9.1/modelsim_ae/linux  

安装 yum install libX11.i686  

启动命令 : /usr/local/altera9.1/modelsim_ae/linuxaloem/vsim -c -do sim1.do  

注:第一次启动可能会不成功,提示一个库文件没有安装的,yum install -y 安装相应的库即可  