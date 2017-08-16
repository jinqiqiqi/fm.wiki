### 安装
* rpm -Uvh <pathtopackage>/diamond.rpm  

* license.dat 到官网上去申请需要填写mac地址 xx-xx-xx-xx-xx-xx  
&nbsp;&nbsp; # http://www.latticesemi.com/en/Support/Licensing.aspx  
&nbsp;&nbsp;![第一步](http://ourn452f7.bkt.clouddn.com/fpga_license1.jpg)  
&nbsp;&nbsp;![第二步](http://ourn452f7.bkt.clouddn.com/fpga3.jpg)  
&nbsp;&nbsp;![第三步](http://ourn452f7.bkt.clouddn.com/fpga_license2.jpg)

* 将license.data 上传到目录/usr/local/diamond/3.7_x64/license  

### license.dat 要新增加项目  
![license配置](http://ourn452f7.bkt.clouddn.com/license.jpg)
* SERVER localhost.localdomain 1234abcd 1710 –localhost.localdomain为主机名 1710为应用端口号  

* DAEMON lattice daemon_path  

* FEATURE ACTIVEHDLLATTICEMIX_LT ALDEC 2017.0300 30-mar-2017 000c29c70810 —注意更换成相对应的mac地址 VENDORSTRING=LSCDIAMOND_A  

* yum -y install redhat-lsb  

* /usr/local/diamond/3.7x64/ispfpga/bin/lin64/lmgrd -l /usr/local/diamond/3.7x64/license/license.log -c   
* /usr/local/diamond/3.7_x64/license/license.dat  

* ps -ef | grep lmgrd  

###### 环境变量输出 路径 /usr/local/export.sh  
!/bin/bash  

export TEMP=/tmp  

export LSCINIPATH=“”  

export LSC_DIAMOND=true  

export TCLLIBRARY=/usr/local/diamond/3.7x64/tcltk/lib/tcl8.5  

export FOUNDRY=/usr/local/diamond/3.7_x64/ispfpga  
  
export PATH=$FOUNDRY/bin/nt:$PATH  