[PHP Profiler - Z-Ray, Blackfire, Tideways](https://sandro-keil.de/blog/2015/02/10/php-profiling-tools/)

## XHProf

### 参考资料
* [Github Repository](https://github.com/phacility/xhprof)
* [使用xhprof进行线上PHP性能追踪及分析](http://avnpc.com/pages/profiler-php-performance-online-by-xhprof)

### 应用案例
文章系统性能问题，经过**数据库优化**和**区块缓存优化**后，发现性能瓶颈转移到了程序处理部分，为此需要先做代码的性能分析，然后尝试寻找优化方案。

#### 部署代码
```shell
mkdir -p /opt/vhosts/xhprof.eefocus.com/output
cd /opt/vhosts/xhprof.eefocus.com
git clone https://github.com/phacility/xhprof
cd xhprof/extension/
/usr/local/php/bin/phpize
./configure --with-php-config=/usr/local/php/bin/php-config
make
make install
yum install -y graphviz
```
加载扩展 - `php.ini`
```ini
[xhprof]
extension = xhprof.so
xhprof.output_dir=/opt/vhosts/xhprof.eefocus.com/output
```
开启Web访问 - `/etc/nginx/sites-enabled/xhprof-eefocus-com.conf`
```nginx
server {
    listen 80;
    server_name xhprof.eefocus.com;
    root /opt/vhosts/xhprof.eefocus.com/xhprof/xhprof_html;
    index index.php index.html index.htm;

    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
        fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;
        fastcgi_pass   unix:/tmp/php-fpm-xhprof-eefocus-com.sock;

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

    access_log /var/log/nginx/xhprof.eefocus.com/access.log access;
    error_log  /var/log/nginx/xhprof.eefocus.com/error.log;
}
```
#### 定制脚本
```shell
touch /opt/vhosts/xhprof.eefocus.com/inject.php
```

```php
<?php
$odds = isset($_SERVER['XHPROF_ODDS']) ? (int)$_SERVER['XHPROF_ODDS'] : 1;

if (mt_rand(1, $odds) == 1) {
    define(XHPROF_PATH, '/opt/vhosts/xhprof.eefocus.com/xhprof');

    //开启xhprof
    xhprof_enable(XHPROF_FLAGS_NO_BUILTINS | XHPROF_FLAGS_MEMORY, [
        'ignored_functions' => [
            'call_user_func',
            'call_user_func_array'
        ]
    ]);

    //在程序结束后收集数据
    register_shutdown_function(function () {
        $xhprof_data = xhprof_disable();

        //让数据收集程序在后台运行
        if (function_exists('fastcgi_finish_request')) {
            fastcgi_finish_request();
        }

        //保存xhprof数据
        include_once XHPROF_PATH . '/xhprof_lib/utils/xhprof_lib.php';
        include_once XHPROF_PATH . '/xhprof_lib/utils/xhprof_runs.php';

        $source = isset($_SERVER['XHPROF_SOURCE']) ? $_SERVER['XHPROF_SOURCE'] : null;
        $source = substr($source, 0, 31);
        $source = preg_replace('/[^\w\.\-]/', '', $source);

        $xhprof_runs = new XHprofRuns_Default();
        $run_id = $xhprof_runs->save_run($xhprof_data, $source);
    });
}
```
#### 注入调用
`/etc/nginx/sites-enabled/www-eefocus-com-article.conf`

```nginx
    # pass the PHP scripts to FastCGI server listening on 127.0.0.1:9000
    location ~ \.php$ {
        fastcgi_param  SCRIPT_FILENAME    $document_root$fastcgi_script_name;
        fastcgi_pass   unix:/tmp/php-fpm-www-eefocus-com-article.sock;
        fastcgi_index  index.php;
        include  fastcgi_params;
        fastcgi_param XHPROF_ODDS 10000;
        fastcgi_param XHPROF_SOURCE "article";
        fastcgi_param PHP_VALUE "auto_prepend_file=/opt/vhosts/xhprof.eefocus.com/inject.php";
    }
```

#### 结果分析
![xhprof-callgraph-article-with-block-cache](https://user-images.githubusercontent.com/610037/29913457-de670238-8e67-11e7-8945-d82f8597f8ed.png)

性能瓶颈点包括：
* PDO创建数据库连接
    * 硬消耗，无法避免
* 数十次MySQL查询
    * 一部分是框架机制限制，难以避免
    * 一部分是程序设计和逻辑，可以尝试重构和优化，工作量较大
* 数十次Memcache查询
    * 使用框架机制，优化余地不大

#### 优化措施
* 升级到PHP 7
* 优化代码逻辑，减少数据库和缓存调用次数