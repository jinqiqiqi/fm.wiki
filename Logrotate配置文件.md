#### www.eefocus.com
```
# nginx access
/var/log/nginx/www.eefocus.com/access.log {
    copytruncate
    daily
    rotate 7
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/www.eefocus.com/192.168.0.163/nginx/access && rsync" /var/log/nginx/www.eefocus.com/access.log-$datetime.gz copylog@192.168.0.42:/data/log-new/www.eefocus.com/192.168.0.163/nginx/access
    endscript
}

# nginx error
/var/log/nginx/www.eefocus.com/error.log {
    copytruncate
    daily
    rotate 7
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/www.eefocus.com/192.168.0.163/nginx/error && rsync" /var/log/nginx/www.eefocus.com/error.log-$datetime.gz copylog@192.168.0.42:/data/log-new/www.eefocus.com/192.168.0.163/nginx/error
    endscript
}

# php-fpm slow
/var/log/php-fpm/www.eefocus.com/slow.log {
    copytruncate
    daily
    rotate 7
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/www.eefocus.com/192.168.0.163/php-fpm/slow && rsync" /var/log/php-fpm/www.eefocus.com/slow.log-$datetime.gz copylog@192.168.0.42:/data/log-new/www.eefocus.com/192.168.0.163/php-fpm/slow
    endscript
}

# php-fpm error
/var/log/php-fpm/www.eefocus.com/error.log {
    copytruncate
    daily
    rotate 7
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/www.eefocus.com/192.168.0.163/php-fpm/error && rsync" /var/log/php-fpm/www.eefocus.com/error.log-$datetime.gz copylog@192.168.0.42:/data/log-new/www.eefocus.com/192.168.0.163/php-fpm/error
    endscript
}
```

#### gg.eefocus.com
```
# nginx access
/var/log/nginx/gg.eefocus.com/access.log {
    copytruncate
    daily
    rotate 1
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/gg.eefocus.com/192.168.0.163/nginx/access && rsync" /var/log/nginx/gg.eefocus.com/access.log-$datetime.gz copylog@192.168.0.42:/data/log-new/gg.eefocus.com/192.168.0.163/nginx/access
    endscript
}

# nginx error
/var/log/nginx/gg.eefocus.com/error.log {
    copytruncate
    daily
    rotate 1
    compress
    missingok
    dateext
    dateyesterday
    lastaction 
        datetime=`date -d yesterday +%Y%m%d`
        rsync -a --rsync-path="mkdir -p /data/log-new/gg.eefocus.com/192.168.0.163/nginx/error && rsync" /var/log/nginx/gg.eefocus.com/error.log-$datetime.gz copylog@192.168.0.42:/data/log-new/gg.eefocus.com/192.168.0.163/nginx/error
    endscript
}
```