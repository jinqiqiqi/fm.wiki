### php 5.4.x 安装
* yum install libicu*
* wget http://downloads.php.net/stas/php-5.4.19.tar.gz
* tar xzf php-5.4.19.tar.gz 
* cd php-5.4.19
* ./configure --prefix=/usr/local/php-5.4.19 --enable-exif --enable-fpm --enable-mbstring --with-config-file-path=/etc/php --with-freetype-dir --with-gd --with-jpeg-dir --with-png-dir --with-iconv-dir --with-mysql=/usr/local/mysql --with-mysqli=/usr/local/mysql/bin/mysql_config --with-pdo-mysql=/usr/local/mysql --with-zlib --with-curl --with-curlwrappers --enable-intl  --with-icu-dir=/usr --with-fpm-user=www --with-fpm-group=www --with-libxml-dir --disable-rpath --enable-bcmath --enable-shmop --enable-sysvsem --with-mcrypt --enable-mbregex --with-openssl --enable-soap --enable-gd-native-ttf --enable-ftp --enable-pcntl --enable-sockets --with-xmlrpc --enable-zip --with-mhash --enable-calendar --with-bz2 --with-gettext --enable-wddx --with-apxs2=/usr/local/apache-2.4.6/bin/apxs
* ./configure --prefix=/usr/local/php-5.4.19 --enable-exif --enable-fpm --enable-mbstring --with-config-file-path=/etc/php --with-freetype-dir --with-gd --with-jpeg-dir --with-png-dir --with-iconv-dir --with-mysql --with-mysqli --with-pdo-mysql --with-zlib --with-curl --with-curlwrappers --enable-intl  --with-icu-dir=/usr --with-fpm-user=www --with-fpm-group=www --with-libxml-dir --disable-rpath --enable-bcmath --enable-shmop --enable-sysvsem --with-mcrypt --enable-mbregex --with-openssl --enable-soap --enable-gd-native-ttf --enable-ftp --enable-pcntl --enable-sockets --with-xmlrpc --enable-zip --with-mhash --enable-calendar --with-bz2 --with-gettext --enable-wddx --with-apxs2=/usr/local/apache-2.4.6/bin/apxs
* make
* make install
* ln -s /usr/local/php-5.4.19 /usr/local/php
* # 创建初始php.ini配置文件
* mkdir -p /etc/php
* cp php.ini-production /etc/php/php-5.4.x.ini
* ln -s /etc/php/php-5.4.x.ini /etc/php/php.ini
* # 创建初始php-fpm配置文件
* mkdir -p /etc/php-fpm
* cp /usr/local/php-5.4.19/etc/php-fpm.conf.default /etc/php-fpm/test-eefocus-com.conf
* mkdir -p /var/log/php/