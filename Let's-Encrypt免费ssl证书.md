#### 第一步安装python2.7  

      tar zxf Python-2.7.8.tgz    
      cd Python-2.7.8    
      ./configure --prefix=/usr/local/python2.7  
      make  
      make install  
      mv /usr/bin/python  /usr/bin/python.2.6.bak  
      ln -s /usr/local/python2.7/bin/python  /usr/bin/python  
###### 注因为系统安装需要使用到python原来的版本所以需要将yum头部更改  
      vim /usr/bin/yum  
      #!/usr/bin/python2.6.bak

#### 生成证书  
      ![证书生成脚本](http://ourn452f7.bkt.clouddn.com/certbot-auto)  

     ./certbot-auto certonly --webroot -w /opt/vhosts/www.datasheet5.com/www/htdocs -d www.datasheet5.com
###### 证书路径一般在 /etc/letsencrypt/live/www.datasheet5.com/  

#### nginx 证书配置
     ssl_certificate /etc/letsencrypt/live/www.datasheet5.com/fullchain.pem;  
     ssl_certificate_key /etc/letsencrypt/live/www.datasheet5.com/privkey.pem;  
     ssl_trusted_certificate /etc/letsencrypt/live/www.datasheet5.com/chain.pem;  

####证书续约 
     ./certbot-auto renew --quiet