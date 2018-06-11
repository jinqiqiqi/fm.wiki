###泛域名证书申请实例

    /usr/local/script/ssl/certbot-auto certonly -d *.eefocus.com -d *.moore8.com  -d *.eeboard.com --manual --preferred-challenges dns --server 
    https://acme-v02.api.letsencrypt.org/directory

* 证书续约
   - ./certbot-auto renew

* 在原有证书上新增域名 
 
      /usr/local/script/ssl/certbot-auto certonly -d *.eefocus.com -d *.cirmall.com --manual --preferred-challenges dns -- 
      server https://acme-v02.api.letsencrypt.org/directory
