## gith 22端口拒绝连接  
###### 测试 ssh -T -p 443 git@ssh.github.com
&nbsp;&nbsp; Hostname ssh.github.com  
&nbsp;&nbsp;  Port 443

## github_key没有权限  
ssh-add id_rsa.pub  
ssh-add id_rsa  
ssh-agent -s   
ssh-add -l  
ssh-add idrsa   
ssh-agent -s   
eval $(ssh-agent -s)   
ssh -T git@github.com   
ssh-add idrsa   
ssh-add idrsa.pub 