## nginx 1.4.x 安装
* wget http://nginx.org/download/nginx-1.4.2.tar.gz
* tar xzf nginx-1.4.2.tar.gz
* cd nginx-1.4.2
* ./configure --user=nobody --group=nobody --prefix=/usr/local/nginx-1.4.2 --with-http_stub_status_module --with-http_ssl_module --with-http_sub_module --with-http_realip_module --with-http_image_filter_module --with-pcre=/root/source/pcre-8.33 --conf-path=/etc/nginx/nginx.conf --http-log-path=/var/log/nginx/access.log --error-log-path=/var/log/nginx/error.log --pid-path=/var/run/nginx.pid
* make
* make install
* ln -s /usr/local/nginx-1.4.2 /usr/local/nginx
* mkdir -p /var/log/nginx
* mkdir -p /etc/nginx/sites-available
* mkdir -p /etc/nginx/sites-enabled
* touch /etc/nginx/sites-available/test-eefocus-com.conf
* ln -s /etc/nginx/sites-available/test-eefocus-com.conf /etc/nginx/sites-enabled/test-eefocus-com.conf

* # 配置
   * user nobody nobody;
   * worker_processes 4;
   * worker_rlimit_nofile 65535;
   * events {
   *     use epoll;
   *     worker_connections 65535;
   * }
