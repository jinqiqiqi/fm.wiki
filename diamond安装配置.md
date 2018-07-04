### 安装
* rpm -Uvh <pathtopackage>/diamond.rpm  

* license.dat 到官网上去申请需要填写mac地址 xx-xx-xx-xx-xx-xx  
&nbsp;&nbsp; # http://www.latticesemi.com/en/Support/Licensing.aspx  
&nbsp;&nbsp;![第一步](https://user-images.githubusercontent.com/29887114/42254204-2f4bc6a0-7f78-11e8-8e53-4a67cb23698c.jpg)  
&nbsp;&nbsp;![第二步](https://user-images.githubusercontent.com/29887114/42254206-328ef4f4-7f78-11e8-87c3-1181a826d004.jpg)  
&nbsp;&nbsp;![第三步](https://user-images.githubusercontent.com/29887114/42254209-355c7ecc-7f78-11e8-8e8e-ce5a56e61555.jpg)

* 将license.data 上传到目录/usr/local/diamond/3.7_x64/license  

### license.dat 要新增加项目  
![license配置](https://user-images.githubusercontent.com/29887114/42254260-8b8d80ac-7f78-11e8-9b8f-c1afc5b0970a.jpg)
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