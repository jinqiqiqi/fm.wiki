### php7.2安装
```
yum install libicu*
下载http://cn2.php.net/get/php-7.2.4.tar.bz2/from/this/mirror
tar xzf php-7.2.4.tar.bz2

cd php-7.2.4
./configure --prefix=/usr/local/php-7.2.4 --enable-exif --enable-fpm --enable-mbstring --with-config-file-path=/etc/php --with-freetype-dir --with-gd --with-jpeg-dir --with-png-dir --with-iconv-dir  --with-mysqli --with-pdo-mysql --with-zlib --with-curl  --enable-intl  --with-icu-dir=/usr --with-fpm-user=www --with-fpm-group=www --with-libxml-dir --disable-rpath --enable-bcmath --enable-shmop --enable-sysvsem  --enable-mbregex --with-openssl --enable-soap  --enable-ftp --enable-pcntl --enable-sockets --with-xmlrpc --enable-zip --with-mhash --enable-calendar --with-bz2 --with-gettext --enable-wddx --enable-opcache

make
make install

ln -s /usr/local/php-7.2.4 /usr/local/php
# 创建初始php.ini配置文件
mkdir -p /etc/php
cp php.ini-production /etc/php/php-7.2.x.ini
ln -s /etc/php/php-7.2.x.ini /etc/php/php.ini

# 创建初始php-fpm配置文件
mkdir -p /etc/php-fpm
cp /usr/local/php-7.2.4/etc/php-fpm.conf.default /etc/php-fpm/test-eefocus-com.conf

mkdir -p /var/log/php/
```
### 扩展安装
```
# APCU安装
wget http://pecl.php.net/get/apcu-5.1.11.tgz
tar xzf apcu-5.1.11.tgz

cd apcu-5.1.11.tgz

/usr/local/php-7.2.4/bin/phpize
./configure --with-php-config=/usr/local/php-7.2.4/bin/php-config
make
make install

#sphinx
wget http://pecl.php.net/get/sphinx-9a3d08c.zip

unzip sphinx-9a3d08c.zip

/usr/local/php-7.2.4/bin/phpize
./configure --with-php-config=/usr/local/php-7.2.4/bin/php-config
make
make install

#libmemcached安装用于安装memcached
tar -zxf libmemcached-1.0.18.tar.gz
cd libmemcached-1.0.18.tar.gz

./configure --prefix=/usr/local/libmemcached --with-memcached
make
make install

#安装memcached
git clone https://github.com/php-memcached-dev/php-memcached memcached
cd memcached/
git checkout php7

/usr/local/php-7.2.4/bin/phpize
./configure --with-php-config=/usr/local/php-7.2.4/bin/php-config --with-libmemcached-dir=/usr/local/libmemcached --disable-memcached-sasl

make
make install

#安装memcache
git clone https://github.com/websupport-sk/pecl-memcache memcache
cd memcache

/usr/local/php-7.2.4/bin/phpize
./configure --with-php-config=/usr/local/php-7.2.4/bin/php-config
make
make install

#安装redis
git clone git://github.com/phpredis/phpredis.git
cd phpredis

/usr/local/php-7.2.4/bin/phpize
./configure --with-php-config=/usr/local/php-7.2.4/bin/php-config
make
make install
```