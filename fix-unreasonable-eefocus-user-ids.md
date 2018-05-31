# 数据来源

[与非用户关联的数据库和数据表整理](all-databases-and-tables-related-with-eefocus-users)

# 代码仓库

[[https://github.com/eefocus/DevOps/tree/master/scripts/eefocus-user]]

# 目录结构

```shell
➜  eefocus-user tree
.
├── 1-drop-foreign-key.php
├── 2-build-id-map.php
├── 3-update-user-id.php
├── 4-reset-auto_increment.php
├── 5-fix-bbs.php
├── conf
│   ├── db.php
│   ├── foreign-keys.php
│   └── id-fields.php
├── data
├── lib
│   └── func.php
└── log
```

# 使用方法

```shell
# 去除摩尔吧和电路城数据库中跟用户id有关的外键
php 1-drop-foreign-key.php >log/1.log

# 从用户中心表中的查出所有不正常的大用户id，并匹配正常的用户自增id，结果保存到csv文件
php 2-build-id-map.php >log/2.log

# 读取csv保存的用户id对应关系，更新所有数据库中跟用户id有关的字段
php 3-update-user-id.php >log/3.log

# 重置用户中心表的自增长id
php 4-reset-auto_increment.php >log/4.log

# 修复bbs中产生的极值uid用户，尝试替换成正常的uid
php 5-fix-bbs.php >log/5.log
```