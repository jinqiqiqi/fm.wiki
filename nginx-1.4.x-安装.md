### 安装步骤
```bash
 wget http://nginx.org/download/nginx-1.4.2.tar.gz
 tar xzf nginx-1.4.2.tar.gz
 cd nginx-1.4.2
 ./configure --user=nobody --group=nobody --prefix=/usr/local/nginx-1.4.2 --with-http_stub_status_module --with-http_ssl_module --with-http_sub_module --with-http_realip_module --with-http_image_filter_module --with-pcre=/root/source/pcre-8.33 --conf-path=/etc/nginx/nginx.conf --http-log-path=/var/log/nginx/access.log --error-log-path=/var/log/nginx/error.log --pid-path=/var/run/nginx.pid
 make
 make install
 ln -s /usr/local/nginx-1.4.2 /usr/local/nginx
 mkdir -p /var/log/nginx
 mkdir -p /etc/nginx/sites-available
 mkdir -p /etc/nginx/sites-enabled
 touch /etc/nginx/sites-available/test-eefocus-com.conf
 ln -s /etc/nginx/sites-available/test-eefocus-com.conf /etc/nginx/sites-enabled/test-eefocus-com.conf

```

### 配置
#### nginx.conf模板
```
server {
    listen 80;
    server_name main.eefocus.com www.eefocus.com;
    root /opt/vhosts/www.eefocus.com/release/www;
    index index.html index.php index.htm;

    # Dispatch to Xoops Engine entry
    # API subdoamin
    if ($host ~* ^api\.(.*)$) {
        rewrite ^(.*)$      /api.php   last;
        break;
    }
    # Feed subdomain
    if ($host ~* ^feed\.(.*)$) {
        rewrite ^(.*)$      /feed.php   last;
        break;
    }
    # Widget subdoamin
    if ($host ~* ^widget\.(.*)$) {
        rewrite ^(.*)$      /widget.php   last;
        break;
    }
    if (!-e $request_filename) {
        # Admin route
        rewrite ^/admin(/(.*)?)?$     /admin.php   last;
        # API route
        rewrite ^/api/(.*)$     /api.php    last;
        # Feed route
        rewrite ^/feed/(.*)$    /feed.php   last;
        # Widget route
        rewrite ^/widget/(.*)$  /widget.php last;
        # sso route
        rewrite ^/(sso(.*))$    /$1 last;
        # Default app route
        rewrite ^/(.+)$         /app.php    last;
    }

    # Integrated with simplesamlphp
    location ~ ^/sso/(.+\.php.*)$ {
        alias /opt/vhosts/ssp-client/www/$1;

        fastcgi_split_path_info ^(.+\/module\.php)(/.+)$;
        fastcgi_pass   unix:/tmp/php-fpm-www-eefocus-com.sock;
        fastcgi_index  index.php;
        fastcgi_param  PATH_INFO $fastcgi_path_info;
        include  fastcgi_params.sso;
    }

    location ~ /sso(.*) {
        #autoindex on;
        alias /opt/vhosts/ssp-client/www/$1;
    }

    location ~ ^/sso/(.*) {
        alias /opt/vhosts/ssp-client/www/$1;
    }

    #http auth
    location ~ ^/api.php {
        auth_basic "pi_auth";
        auth_basic_user_file /data/vhosts/account.eefocus.com.pi/var/http-auth/passwd-pi;

        location ~ \.php$ {
               fastcgi_pass   unix:/tmp/php-fpm-www-eefocus-com.sock;

               fastcgi_index  index.php;
               include  fastcgi_params;
        }
    }
    location ~ ^/module/forum/(data|config)/.*\.(php|htm|html|shtml) {
        deny all;
    }

    location ~ ^/module/forum/(uc_server|uc_client)/data/.*\.(php|htm|html|shtml) {
        deny all;
    }
    location ~ ^/asset/.*\.php {
        deny all;
    }


    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
        fastcgi_pass   unix:/tmp/php-fpm-www-eefocus-com.sock;

        fastcgi_index  index.php;
        include  fastcgi_params;
    }


    # Static files.
    # Set expire headers, Turn off access log
    location ~* \.(jpg|jpeg|gif|png|ico|css|js|html|htm)$ {
        access_log off;
        expires max;
        add_header Cache-Control public;
    }

    location ~* \.(eot|ttf|woff)$ {
        add_header Access-Control-Allow-Origin *;
    }
    access_log /var/log/nginx/www.eefocus.com/access.log access;
    error_log  /var/log/nginx/www.eefocus.com/error.log;
}
```
### 注意事项
1. 方便起见, 可以使用 yum 安装，然后根据需要安装扩展。