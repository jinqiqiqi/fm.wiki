# 与非网
`mysql://192.168.0.81:3314/pi_main_eefocus`

### eef_common_member
  
Field | Type | Memo
--- | --- | ---
uid | mediumint(8) unsigned | UNIQUE KEY

## 文章
`mysql://192.168.0.81:3314/pi_article_eefocus`
## 用户系统
`mysql://192.168.0.81:3311/pi_account_eefocus`

### eef_core_user_account

Field | Type | Memo
--- | --- | ---
id | int(10) unsigned  | UNIQUE KEY

## ...

# 爱板网

## WordPress

`mysql://192.168.0.81:3306/temp_eeboards`

### wp_users

Field | Type | Memo
--- | --- | ---
eefocus_uid | int(11) | UNIQUE KEY

## 商城

`mysql://192.168.0.81:3306/temp_eeboards_shop`

### users

Field | Type | Memo
--- | --- | ---
eefocus_uid | int(11) | UNIQUE KEY

## 经验

`mysql://*.*.*.*:3307/eeboards_jingyan`

### article_comments

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY
last_reply_user_id | int(11) | KEY
delete_by | int(11) | KEY

### article_likes

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### article_replies

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY
delete_by | int(11) | KEY

### article_versions

Field | Type | Memo
--- | --- | ---
owner_id | int(11) | KEY

### articles

Field | Type | Memo
--- | --- | ---
owner_id | int(11) | KEY

### articles_reviewed

Field | Type | Memo
--- | --- | ---
reviewer_id | int(11) | KEY

### favorites

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### files

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### hot_users

Field | Type | Memo
--- | --- | ---
user_id | int(11) | PRIMARY KEY

### month_stars

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### notifications

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### stars

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY

### user_bans

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY
operator_user_id | int(11) |

### user_followers

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY
follower_id | int(11) | KEY

### users

Field | Type | Memo
--- | --- | ---
id | int(11) | PRIMARY KEY

### visitors

Field | Type | Memo
--- | --- | ---
user_id | int(11) | KEY
visitor_id | int(11) | KEY

## 论坛

# 电路城

`mysql://192.168.0.81:3307/cndzz`

### users

Field | Type | Memo
--- | --- | ---
id| int(11) | UNIQUE KEY
## 论坛
`mysql://192.168.0.81:3307/cndzz_forum`

### bbs_common_member

Field | Type | Memo
--- | --- | ---
uid| mediumint(8) unsigned | UNIQUE KEY

# 摩尔吧

`mysql://192.168.0.81:3315/moore8`

### member

Field | Type | Memo
--- | --- | ---
user_id| int(10) | UNIQUE KEY