## 如何创建HTML5 Banner
1. 在七牛上新开一个存储空间，可以命名为linear-201804这样，方便管理。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
2. 修改所有图片的文件名，去掉特殊符号，加上特殊id，比如这个是linear的5560号广告，就改成5560_xxx.jpp。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
3. 将图片传到七牛上。
4. 打开js文件，将引用的图片来源改成七牛的链接。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
5. 适当修改js文件名，然后上传至七牛。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
6. 打开html文件，将顶部引用的js文件来源改成七牛的链接。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
7. 将html文件上传至七牛，成功后复制外链，然后试试在浏览器里是否可以打开，能打开说明已经成功90%了。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
8. 在gg上新建一个banner，注意要选 ~supplyframe html banner - url~类型的banner，填入banner尺寸和着陆页url。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
9. 将此段代码修改并粘贴到代码框。要修改的地方：
    * 顶部的width和height改成广告的尺寸。
    * src改成html的七牛链接。
![](http://ourn452f7.bkt.clouddn.com/banner2.png)
10. 保存，检查。
