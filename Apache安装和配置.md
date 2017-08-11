### 安装步骤
```
# 下载需要的扩展包
wget http://mirror.esocc.com/apache/httpd/httpd-2.4.6.tar.gz  
wget http://apache.fayea.com/apache-mirror/apr/apr-1.4.8.tar.gz  
wget http://apache.fayea.com/apache-mirror/apr/apr-util-1.5.2.tar.gz  
wget http://apache.fayea.com/apache-mirror/apr/apr-iconv-1.2.1.tar.gz  

tar xzf httpd-2.4.6.tar.gz  
tar xzf apr-1.4.8.tar.gz  
tar xzf apr-util-1.5.2.tar.gz  
tar xzf apr-iconv-1.2.1.tar.gz  

mv apr-1.4.8 httpd-2.4.6/srclib/apr  
mv apr-util-1.5.2 httpd-2.4.6/srclib/apr-util  
mv apr-iconv-1.2.1 httpd-2.4.6/srclib/apr-iconv  

# 如果www已经存在可以跳过一下两行
/usr/sbin/groupadd www  
/usr/sbin/useradd -r -g www www  

cd httpd-2.4.6  
./configure --prefix=/usr/local/apache-2.4.6 --enable-so --enable-deflate=shared --enable-ssl=shared --enable-expires=shared --enable-headers=shared --enable-rewrite=shared --enable-static-support --with-included-apr --with-mpm=prefork --enable-cache --enable-file-cache --enable-modules --enable-proxy --enable-proxy-ajp --enable-proxy-connect --enable-proxy-http --with-pcre=/usr/local/pcre --localstatedir=/etc/apache
make  
make install  

ln -s /usr/local/apache-2.4.6 /usr/local/apache  

mkdir -p /var/log/apache  

# 虚拟主机配置文件源目录，每个域名一个文件  
mkdir -p /etc/apache/sites-available  
touch /etc/apache/sites-available/test-eefocus-com.conf  

# 当前启用虚拟主机配置文件目录，只包含来自site-available的软连接  
mkdir -p /etc/apache/sites-enabled  
ln -s /etc/apache/sites-available/test-eefocus-com.conf /etc/apache/sites-enabled/test-eefocus-com.conf 
``` 