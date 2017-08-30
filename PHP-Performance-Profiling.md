## XHProf

### 参考资料
* [Github Repository](https://github.com/phacility/xhprof)
* [使用xhprof进行线上PHP性能追踪及分析](http://avnpc.com/pages/profiler-php-performance-online-by-xhprof)

### 应用案例
文章系统性能问题，经过**数据库优化**和**区块缓存优化**后，发现性能瓶颈转移到了程序处理部分，为此需要先做代码的性能分析，然后尝试寻找优化方案。

#### 部署代码
```
mkdir -p /opt/vhosts/xhprof.eefocus.com/output
cd /opt/vhosts/xhprof.eefocus.com
git clone https://github.com/phacility/xhprof
cd xhprof/extension/
/usr/local/php/bin/phpize
./configure --with-php-config=/usr/local/php/bin/php-config
make
make install
```
加载扩展`php.ini`
```
[xhprof]
extension = xhprof.so
xhprof.output_dir=/opt/vhosts/xhprof.eefocus.com/output
```
#### 定制脚本
```

```

#### 注入调用

#### 结果分析