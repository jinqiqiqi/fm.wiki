## sso证书请求
###生成证书
1. openssl genrsa -des3 2048 -out server.key
2. openssl req -new -key server.key –out server.csr   #输入以下相应的参数    
   1.CN  
   2.Jiangsu    
   3.Suzhou   
   4.Suzhou Green Matrix Network Technology Co.,Ltd  
   5.technology  
   6.*.eefocus.com  
   7.空  
   8.空 