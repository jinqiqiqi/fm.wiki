# Log Book

#### 2017/08/10
* 修复半导体中文版所提bug
    * 浏览器顶部的菜单栏，工具栏等都选上，banner的下部被遮挡。
        * 原因：浏览高度不足，内容太多；
        * 解决办法：取浏览器可视高度，决定是否取消全屏滚动，并单独为此设置媒体查询
    * 页面上不能点击的地方鼠标上移是小手的形状，例如大banner图上的地区名称。
    * 关于火狐和IE可以打开禁止打开页面的bug
         * 原因：火狐和IE解决顺序与谷歌不同
           Chrome顺序：onclick -> href -> target；
           IE和Firefox顺序：onclick -> target -> href
         * 解决办法：1.直接`<a target=”_blank”>hahah</a>`； 2.通过onclick阻止浏览器默认事件；