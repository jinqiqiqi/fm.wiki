[工具配置](工具配置) ▶ [wiki](wiki)


#### 使用GitHub/GitLab系统自带的wiki。
##### Wiki本地编辑方案：
鉴于GitHub/GitLab的wiki可以通过git的方式拉到本地，所以可以在本地完成编辑后再用git推到服务器的方式，来提高wiki编写效率。[^1]
###### Install Gollum
```
gem install gollum
gem install github-markdown
gem install gollum-rugged_adapter
```

###### Clone your wiki
```
git clone <wiki repository>
cd <wiki repository>

```

###### Start Gollum and edit locally
```
gollum --adapter rugged
```
> 添加对中文的支持

#### ~~尝试过使用Confluence，但是因为版权问题，已经放弃对破解版的使用。~~


----

[^1]: 两个系统的wiki支持markdown语法，可以在本地建立markdown的preview环境，完成编辑与预览后，再推送到服务器。
