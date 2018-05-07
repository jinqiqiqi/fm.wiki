## Image Watermark
*  在刘卓调研的基础上测试了，能满足选择性给图片加水印的功能。
*  袁倩提出要有给所有图片加水印的功能，这个插件有这个功能，不过要去插件的设置页面设置下。不知道是否能满足需求。  

## W3 Total Cache
*  插件设置参考
   *  https://www.douban.com/note/563132372/
*  修改ngix配置
   *  加上w3 total cache的配置    
*  wptouch冲突  
   *  解决方法参考：https://wordpress.org/support/topic/w3-total-cache-causes-wp-touch-to-be-disabled/
*  清缓存时报错
   *  插件升级到最新0.9.7，解决问题。
*  使用情况
   *  docker环境上安装后，发布文章/访问页面没有发现什么错误，具体细节问题需要再测试。  
*  插件使用有影响文件
   *  advanced-cache.php
   *  master.php
   *  nginx.conf  ?

## WPtouch
### 新旧插件对比
* 过滤URL（设置-一般-显示），旧版有此设置，新版需要升级到Pro

    ![_20180428152311](https://user-images.githubusercontent.com/16069185/39393507-86485efa-4af8-11e8-8c51-2989c99da5ad.png)
* 设置博客列表样式，设置是一样的，但是展示样式不一样（不知道是否需要修改其他地方）
    * 旧版设置

    ![_20180428155209](https://user-images.githubusercontent.com/16069185/39393816-5af4e120-4afc-11e8-925e-7b6997b2c5b1.png)

    * 新版设置

    ![_20180428155156](https://user-images.githubusercontent.com/16069185/39393832-904427c8-4afc-11e8-8148-d1f894e043fc.png)
* 菜单-图标集设置不一样（新版比旧版少一部分，不知道旧版是否为自己上传）
    * 旧版

    ![_20180428172802](https://user-images.githubusercontent.com/16069185/39394854-93674f22-4b09-11e8-9b18-5d1daa7208e6.png)

    * 新版设置

    ![_20180428172910](https://user-images.githubusercontent.com/16069185/39394861-ad254b08-4b09-11e8-81b2-c6f890a30e5a.png)
* 旧版有设置导航下拉菜单选项的地方，新版未找到
    * 旧版设置

![_20180428173249](https://user-images.githubusercontent.com/16069185/39394902-2ee1d88c-4b0a-11e8-901f-55f123449347.png)

### 按照旧版插件修改的地方
* 修改主题颜色

![_20180428160839](https://user-images.githubusercontent.com/16069185/39393996-9dbaaeca-4afe-11e8-90f7-45a5164d48bb.png)
* 修改博客设置

![_20180428155156](https://user-images.githubusercontent.com/16069185/39393832-904427c8-4afc-11e8-8148-d1f894e043fc.png)