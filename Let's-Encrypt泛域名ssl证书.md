### 泛域名证书申请实例
```
    /usr/local/script/ssl/certbot-auto certonly -d *.eefocus.com -d *.moore8.com  -d *.eeboard.com --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory
```
* 证书续约
   - ./certbot-auto renew

* 在原有证书上新增域名 
  * *.eefocus.com 是原有域名，一下命令代表将 *.cirmall.com 加到原有域名证书下。
```
      /usr/local/script/ssl/certbot-auto certonly -d *.eefocus.com -d *.cirmall.com --manual --preferred-challenges dns --server https://acme-v02.api.letsencrypt.org/directory
```
