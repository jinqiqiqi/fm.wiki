# 与非网
`mysql://192.168.0.81:3314/pi_main_eefocus`

主站也有discuz数据库，使用了与非用户ID作为uid

Table | Field | Type | Memo
--- | --- | --- | ---
eef_core_user_account | id | int(10) unsigned  | PRIMARY KEY
eef_activity_activity | submitter | int(10) unsigned  | KEY
eef_activity_admin_user | user_id | int(11)  | 
eef_activity_answer_log | user_id | int(11)  | 
eef_activity_award_log | user_id | int(11)  | 
eef_activity_burnon_ans | uid | int(11)  | 
eef_activity_downmsg | user_id | int(10)  | 
eef_activity_draw_times | user_id | int(11)  | 
eef_activity_engineer_comment | user_id | int(11)  | 
eef_activity_engineerday2015_votelist | uid | int(11)  | 
eef_activity_engineerday_comment | user_id | int(11)  | 
eef_activity_engineerday_like | user_id | int(11)  | 
eef_activity_engineerday_like | liker | int(11)  | 
eef_activity_invite | invite_id | bigint(20) unsigned  | 
eef_activity_invite | invited_id | bigint(20) unsigned  | 
eef_activity_like_log | user_id | int(11)  | 
eef_activity_like_log | liker | int(11)  | 
eef_activity_personinfo | uid | int(20)  | 
eef_activity_project | uid | int(10)  | 
eef_activity_questions | uid | int(10)  | 
eef_activity_questions | invite_id | int(11)  | 
eef_activity_task | user_id | int(11)  | 
eef_activity_te_connectivity | user_id | int(11) unsigned  | 
eef_activity_tek_ans | user_id | int(11)  | PRIMARY KEY
eef_activity_tek_ans | inviter_id | int(11)  | 
eef_activity_tek_award | user_id | int(11)  | 
eef_activity_tek_invite | user_id | int(11)  | 
eef_activity_visit | uid | int(10) unsigned  | 
eef_activity_vote_log | voter_id | int(15)  | 
eef_blog_article | uid | int(10) unsigned  | 
eef_blog_author | uid | int(10) unsigned  | 
eef_blog_block | uid | int(10) unsigned  | 
eef_blog_category | uid | int(10) unsigned  | 
eef_blog_footprint | uid | int(10) unsigned  | 
eef_blog_media | uid | int(10) unsigned  | 
eef_blog_visit | uid | int(10) unsigned  | 
eef_comment_post | uid | int(10) unsigned  | 
eef_comment_root | author | int(10) unsigned  | 
eef_core_audit | user | int(10) unsigned  | 
eef_core_session | uid | int(10) unsigned  | 
eef_core_user_data | uid | int(10) unsigned  | 
eef_core_user_role | uid | int(10) unsigned  | 
eef_enewsletter_archive | submitter | int(10) unsigned  | 
eef_enewsletter_log | user_id | int(11)  | 
eef_enewsletter_user | user_id | int(11)  | 
eef_member_member | uid | int(10) unsigned  | 
eef_member_profile | uid | int(10) unsigned  | 
eef_page_page | user | int(10) unsigned  | 
eef_resource_article | uid | int(10) unsigned  | 
eef_resource_draft | uid | int(10) unsigned  | 
eef_resource_media | uid | int(10) unsigned  | 
eef_survey_data | uid | int(10) unsigned  | 
eef_survey_project | uid | int(10) unsigned  | 
eef_survey_record | uid | int(10) unsigned  | 
eef_uclient_log | uid | int(10) unsigned  | 
eef_vote_answer_log | user_id | int(11)  | 
eef_vote_poll | user_id | int(11)  | 

## 社区

* pi_ams_eefocus
* pi_analog_eefocus
* pi_atmel_eefocus
* ~~pi_automotive_eefocus~~
* ~~pi_designspark_eefocus~~
* ~~pi_eeboards_eefocus~~
* ~~pi_fairchild_eefocus~~
* pi_freescale_eefocus
* pi_infineon_eefocus
* ~~pi_ledlight_eefocus~~ (可访问)
* pi_linear_eefocus
* ~~pi_maximmini_eefocus~~
* ~~pi_mcu_eefocus~~
* pi_openhw_eefocus
* pi_rf_eefocus
* pi_rohm_eefocus
* pi_st_eefocus
* ~~pi_tensilica_eefocus~~ (可访问)
* ~~pi_tm_eefocus~~

论坛xbigwheels，dsu等插件存在uid相关表

Table | Field | Type | Memo
--- | --- | --- | ---
eef_core_user_account | id | int(10) unsigned  | PRIMARY KEY
eef_article_article | uid | int(10) unsigned  | KEY
eef_article_draft | uid | int(10) unsigned  | KEY
eef_article_media | uid | int(10) unsigned  | KEY
eef_article_visit | uid | int(10) unsigned  | 
eef_core_audit | user | int(10) unsigned  | 
eef_core_session | uid | int(10) unsigned  | 
eef_core_user_data | uid | int(10) unsigned  | 
eef_core_user_role | uid | int(10) unsigned  | 
eef_document_detail | uid | int(10) unsigned  | 
eef_member_member | uid | int(10) unsigned  | 
eef_member_profile | uid | int(10) unsigned  | 
eef_page_page | user | int(10) unsigned  | 
eef_search_log | uid | int(10) unsigned  | 
eef_survey_submission | uid | int(10) unsigned  | 
eef_video_video | submitter | int(10) unsigned  | 
--- | --- | --- | ---
eef_activity_game_log | uid | int(10) unsigned  | 
eef_activity_activity | submitter | int(10) unsigned  | KEY
eef_activity_visit | uid | int(10) unsigned  | 
eef_activity_arm_votelist_cm | uid | int(11)  | KEY
eef_activity_vote_log | voter_id | int(15)  | 
eef_faq_answer | submitter | int(10) unsigned  | 
eef_faq_question | submitter | int(10) unsigned  | 

#### pi_freescale_eefocus
Table | Field | Type | Memo
--- | --- | --- | ---
eef_activity_bbs_post_tags | user_id | int(11)  | 
eef_activity_ftfactivity2017 | inviter | int(11)  | 
eef_activity_lpc_personinf | uid | int(10)  | 
eef_activity_lpccontest_synchronize | authorid | int(10)  | 
eef_blog_article | uid | int(10) unsigned  | KEY
eef_blog_author | uid | int(10) unsigned  | KEY
eef_blog_block | uid | int(10) unsigned  | KEY
eef_blog_category | uid | int(10) unsigned  | KEY
eef_blog_footprint | uid | int(10) unsigned  | 
eef_blog_media | uid | int(10) unsigned  | KEY
eef_blog_visit | uid | int(10) unsigned  | 
eef_comment_post | uid | int(10) unsigned  | 
eef_comment_root | author | int(10) unsigned  | 
eef_solution_solution | uid | int(10) unsigned  | 

#### pi_infineon_eefocus
Table | Field | Type | Memo
--- | --- | --- | ---
eef_industryhall_contact | user_id | int(11)  | 
eef_industryhall_favor | user_id | int(11)  | 
eef_techarticle_article | uid | int(10) unsigned  | 
eef_techarticle_draft | uid | int(10) unsigned  | 
eef_techarticle_media | uid | int(10) unsigned  | 
eef_techarticle_visit | uid | int(10) unsigned  | 

#### pi_ledlight_eefocus
Table | Field | Type | Memo
--- | --- | --- | ---
eef_member_visitor | uid | int(10) unsigned  | 

## 文章
`mysql://192.168.0.81:3314/pi_article_eefocus`

Table | Field | Type | Memo
--- | --- | --- | ---
eef\_comment\_post | uid | int(10) unsigned  | KEY

文章系统只有评论区会和用户交互，其他都只能是运营编辑发帖编辑之类的。


## 用户系统
`mysql://192.168.0.81:3311/pi_account_eefocus`

Table | Field | Type | Memo
--- | --- | --- | ---
eef_core_user_account | id | int(10) unsigned  | PRIMARY KEY
eef_campaign_info | uid | int(10) unsigned  | 
eef_core_audit | user | int(10) unsigned  | 
eef_core_session | uid | int(10) unsigned  | 
eef_core_user_data | uid | int(10) unsigned  | 
eef_core_user_role | uid | int(10) unsigned  | 
eef_message_message | uid_from | int(11) unsigned  | 
eef_message_message | uid_to | int(11) unsigned  | 
eef_message_notification | uid | int(11) unsigned  | 
eef_organization_profile | uid | int(10) unsigned  | 
eef_page_page | user | int(10) unsigned  | 
eef_user_compound | uid | int(10) unsigned  | 
eef_user_custom_connection | uid | int(10) unsigned  | 
eef_user_custom_education | uid | int(10) unsigned  | 
eef_user_custom_interest | uid | int(10) unsigned  | 
eef_user_custom_invite | uid | int(10) unsigned  | 
eef_user_custom_invite | inviter | int(10) unsigned  | 
eef_user_custom_social | uid | int(10) unsigned  | 
eef_user_custom_subscription | uid | int(10) unsigned  | 
eef_user_custom_work | uid | int(10) unsigned  | 
eef_user_log | uid | int(10) unsigned  | 
eef_user_privacy_user | uid | int(10) unsigned  | 
eef_user_profile | uid | int(10) unsigned  | 
eef_user_timeline_log | uid | int(10) unsigned  | 

## ...

# 爱板网

## WordPress

`mysql://192.168.0.81:3306/temp_eeboards`

Table | Field | Type | Memo
--- | --- | --- | ---
wp_users | eefocus_uid | int(11) | UNIQUE KEY

## 商城

`mysql://192.168.0.81:3306/temp_eeboards_shop`

Table | Field | Type | Memo
--- | --- | --- | ---
users | eefocus_uid | int(11) | UNIQUE KEY

## 经验

`mysql://*.*.*.*:3307/eeboards_jingyan`

Table | Field | Type | Memo
--- | --- | --- | ---
article_comments | user_id | int(11) | KEY
\- | last_reply_user_id | int(11) | KEY
\- | delete_by | int(11) | KEY
article_likes | user_id | int(11) | KEY
article_replies | user_id | int(11) | KEY
\- | delete_by | int(11) | KEY
article_versions | owner_id | int(11) | KEY
articles | owner_id | int(11) | KEY
articles_reviewed | reviewer_id | int(11) | KEY
favorites | user_id | int(11) | KEY
files | user_id | int(11) | KEY
hot_users | user_id | int(11) | PRIMARY KEY
month_stars | user_id | int(11) | KEY
notifications | user_id | int(11) | KEY
stars | user_id | int(11) | KEY
user_bans | user_id | int(11) | KEY
\- | operator_user_id | int(11) |
user_followers | user_id | int(11) | KEY
\- | follower_id | int(11) | KEY
users | id | int(11) | PRIMARY KEY
visitors | user_id | int(11) | KEY
\- | visitor_id | int(11) | KEY

## 论坛

`mysql://*.*.*.*:3306/temp_eeboards`

Table | Field | Type | Memo
--- | --- | --- | ---
bbs_ucenter_members | eefocus_uid | int(11) | UNIQUE KEY

# 电路城

`mysql://192.168.0.81:3307/cndzz`

Table | Field | Type | Memo
--- | --- | --- | ---
users | id | int(11) unsigned  | PRIMARY KEY
activity | user_id | int(11) unsigned  | FOREIGN KEY
circuit_comments | user_id | int(11) unsigned  | FOREIGN KEY
circuit_comments | last_reply_user_id | int(11) unsigned  | FOREIGN KEY
circuit_comments | delete_by | int(11) unsigned  | 
circuit_likes | user_id | int(11) unsigned  | FOREIGN KEY
circuit_prize | user_id | int(11) unsigned  | 
circuit_purchases | user_id | int(11) unsigned  | FOREIGN KEY
circuit_replies | user_id | int(11) unsigned  | FOREIGN KEY
circuit_replies | delete_by | int(11) unsigned  | 
circuit_rereplies | user_id | int(11) unsigned  | FOREIGN KEY
circuit_rereplies | delete_by | int(11) unsigned  | 
circuit_review | user_id | int(11) unsigned  | FOREIGN KEY
circuit_status_changes | user_id | int(11) unsigned  | FOREIGN KEY
circuit_view_log | user_id | int(11) unsigned  | KEY
circuit_wishlist | user_id | int(11) unsigned  | FOREIGN KEY
circuits | owner_id | int(11) unsigned  | FOREIGN KEY(sellers)
circuits_reviewed | reviewer_id | int(11) unsigned  | FOREIGN KEY
coupon_used | user_id | int(11) unsigned  | FOREIGN KEY
coupons | user_id | int(11) unsigned  | FOREIGN KEY
earnings_stat | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
earnings_stat | confirm_by | int(11) unsigned  | FOREIGN KEY
feedback_replies | user_id | int(11) unsigned  | FOREIGN KEY
feedbacks | user_id | int(11) unsigned  | FOREIGN KEY
files | user_id | int(11) unsigned  | FOREIGN KEY
graduation_comment | user_id | int(11) unsigned  | 
hot_sellers | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
invite_codes | user_id | int(11) unsigned  | FOREIGN KEY
manufacturers | user_id | int(11) unsigned  | 
notifications | user_id | int(11) unsigned  | FOREIGN KEY
orders | user_id | int(11) unsigned  | FOREIGN KEY
seller_banking | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
seller_contact_info | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
seller_earnings | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
seller_payment_log | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
seller_payment_log | paid_by | int(11) unsigned  | FOREIGN KEY
seller_payments | user_id | int(11) unsigned  | FOREIGN KEY(sellers)
seller_payments | paid_by | int(11) unsigned  | FOREIGN KEY
sellers | user_id | int(11) unsigned  | FOREIGN KEY
ti_pinglun | user_id | int(11) unsigned  | 
topic_answer | user_id | int(11) unsigned  | 
topic_invite | user_id | int(11) unsigned  | 
topic_invite | inviter_id | int(11) unsigned  | 
topic_prize | user_id | int(11) unsigned  | 
topic_profile | user_id | int(11) unsigned  | 
topic_vote | user_id | int(11) unsigned  | KEY
user_award_log | user_id | int(11) unsigned  | 
user_bans | user_id | int(11) unsigned  | FOREIGN KEY
user_bans | operator_user_id | int(11) unsigned  | FOREIGN KEY
user_coupons | user_id | int(11) unsigned  | 
user_draw_times | user_id | int(11) unsigned  | 
user_draw_times_common | user_id | int(11) unsigned  | 
user_followers | user_id | int(11) unsigned  | FOREIGN KEY
user_followers | follower_id | int(11) unsigned  | FOREIGN KEY
user_invite_codes | user_id | int(11) unsigned  | FOREIGN KEY
user_profile | user_id | int(11) unsigned  | FOREIGN KEY
user_tasks | user_id | int(11) unsigned  | 
user_tokens | user_id | int(11) unsigned  | FOREIGN KEY
users_fouryears | user_id | int(11) unsigned  | PRIMARY KEY
wish_comments | user_id | int(11) unsigned  | FOREIGN KEY
wish_comments | delete_by | int(11) unsigned  | 
wish_helper | user_id | int(11) unsigned  | 
wish_likes | user_id | int(11) unsigned  | FOREIGN KEY
wishlist | user_id | int(11) unsigned  | FOREIGN KEY
wishlist | delete_by | int(11) unsigned  | 

## 论坛

`mysql://192.168.0.81:3307/cndzz_forum`

**电路城论坛没有使用eefocus_uid，所有使用uid的表都需要更新**


Table | Field | Type | Memo
--- | --- | --- | ---
bbs_common_admincp_cmenu | uid | mediumint(8) unsigned  | KEY
bbs_common_admincp_member | uid | int(10) unsigned  | PRIMARY KEY
bbs_common_admincp_session | uid | mediumint(8) unsigned | KEY
bbs_common_block | uid | mediumint(8) unsigned |
bbs_common_block_favorite | uid | mediumint(8) unsigned |
bbs_common_block_item_data | uid | mediumint(8) unsigned |
bbs_common_block_permission | uid | mediumint(8) unsigned | KEY
bbs_common_card | uid | mediumint(8) unsigned |
bbs_common_card_log | uid | mediumint(8) unsigned |
bbs_common_credit_log | uid | mediumint(8) unsigned | KEY
bbs_common_credit_rule_log | uid | mediumint(8) unsigned | KEY
bbs_common_credit_rule_log_field | uid | mediumint(8) unsigned | KEY
bbs_common_devicetoken | uid | int(10) unsigned  | PRIMARY KEY
bbs_common_diy_data | uid | mediumint(8) unsigned |
bbs_common_grouppm | authorid | mediumint(8) unsigned |
bbs_common_invite | uid | mediumint(8) unsigned |
\- | fuid | mediumint(8) unsigned |
bbs_common_magiclog | uid | mediumint(8) unsigned | KEY
\- | targetuid | mediumint(8) unsigned | KEY
bbs_common_member | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_action_log | uid | mediumint(8) unsigned | KEY
bbs_common_member_connect | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_count | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_crime | uid | mediumint(8) unsigned | KEY
\- | operatorid | mediumint(8) unsigned |
bbs_common_member_field_forum | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_field_home | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_forum_buylog | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_grouppm | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_log | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_magic | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_medal | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_newprompt | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_profile | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_security | uid | mediumint(8) unsigned | KEY
bbs_common_member_secwhite | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_stat_field | users | mediumint(8) unsigned |
bbs_common_member_status | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_validate | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_verify | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_verify_info | uid | mediumint(8) unsigned | KEY
bbs_common_member_wechat | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_member_wechatmp | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_myinvite | fromuid | mediumint(8) unsigned |
\- | touid | mediumint(8) unsigned | KEY
bbs_common_mytask | uid | mediumint(8) unsigned | KEY
bbs_common_onlinetime | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_common_plugin_luckypost | uid | mediumint(8) unsigned | KEY
bbs_common_plugin_luckypost_collectionlog | uid | mediumint(8) unsigned | KEY
bbs_common_report | uid | mediumint(8) unsigned |
bbs_common_searchindex | uid | mediumint(8) unsigned |
bbs_common_session | uid | mediumint(8) unsigned | KEY
bbs_common_statuser | uid | mediumint(8) unsigned | KEY
bbs_common_template_permission | uid | mediumint(8) unsigned | KEY
bbs_common_uin_black | uid | mediumint(8) unsigned | KEY
bbs_connect_disktask | uid | mediumint(8) unsigned |
bbs_connect_feedlog | uid | mediumint(8) unsigned |
bbs_connect_memberbindlog | uid | mediumint(8) unsigned |
bbs_connect_postfeedlog | uid | mediumint(8) unsigned |
bbs_dsu_paulsign | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_access | uid | mediumint(8) unsigned  | PRIMARY KEY
\- | adminuser | mediumint(8) unsigned  | 
bbs_forum_activity | uid | mediumint(8) unsigned | KEY
bbs_forum_activityapply | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_0 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_1 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_2 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_3 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_4 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_5 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_6 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_7 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_8 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_9 | uid | mediumint(8) unsigned | KEY
bbs_forum_attachment_unused | uid | mediumint(8) unsigned | KEY
bbs_forum_collection | uid | mediumint(8) unsigned | KEY
bbs_forum_collectioncomment | uid | mediumint(8) unsigned | KEY
bbs_forum_collectionfollow | uid | mediumint(8) unsigned | KEY
bbs_forum_collectioninvite | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_collectionteamworker | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_creditslog | uid | mediumint(8) unsigned | KEY
bbs_forum_debate | uid | mediumint(8) unsigned | KEY
bbs_forum_debatepost | uid | mediumint(8) unsigned | KEY
bbs_forum_forumfield | founderuid | mediumint(8) unsigned |
bbs_forum_forumrecommend | authorid | mediumint(8) unsigned |
\- | moderatorid | mediumint(8) unsigned |
bbs_forum_groupcreditslog | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_groupinvite | uid | mediumint(8) unsigned  |
bbs_forum_groupuser | uid | mediumint(8) unsigned  | KEY
bbs_forum_hotreply_member | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_medallog | uid | mediumint(8) unsigned  | KEY
bbs_forum_memberrecommend | recommenduid | mediumint(8) unsigned  | KEY
bbs_forum_moderator | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_modwork | uid | mediumint(8) unsigned  | KEY
bbs_forum_order | uid | mediumint(8) unsigned  | KEY
bbs_forum_polloption_image | uid | mediumint(8) unsigned  | KEY
bbs_forum_pollvoter | uid | mediumint(8) unsigned  | KEY
bbs_forum_post | authorid | mediumint(8) unsigned  | KEY
bbs_forum_post_location | uid | mediumint(8) unsigned  | KEY
bbs_forum_postcomment | authorid | mediumint(8) unsigned  | KEY
bbs_forum_postlog | uid | mediumint(8) unsigned  | KEY
bbs_forum_promotion | uid | mediumint(8) unsigned  |
bbs_forum_ratelog | uid | mediumint(8) unsigned  | KEY
bbs_forum_spacecache | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_thread | authorid | mediumint(8) unsigned  | KEY
bbs_forum_threadhidelog | uid | mediumint(8) unsigned  | UNIQUE KEY
bbs_forum_threadlog | uid | mediumint(8) unsigned  | PRIMARY KEY
bbs_forum_threadmod | uid | mediumint(8) unsigned  |
bbs_forum_threadpartake | uid | mediumint(8) unsigned  | KEY
bbs_forum_trade | sellerid | mediumint(8) unsigned  | KEY
bbs_forum_tradecomment | raterid | mediumint(8) unsigned  | KEY
\- | rateeid | mediumint(8) unsigned | KEY
bbs_forum_tradelog | sellerid | mediumint(8) unsigned  | KEY
\- | buyerid | mediumint(8) unsigned | KEY
bbs_forum_warning | operatorid | mediumint(8) unsigned |
\- | authorid | mediumint(8) unsigned  | KEY
bbs_home_album | uid | mediumint(8) unsigned | KEY
bbs_home_appcreditlog | uid | mediumint(8) unsigned  | KEY
bbs_home_blacklist | uid | mediumint(8) unsigned  | PRIMARY KEY
\- | buid | mediumint(8) unsigned  | PRIMARY KEY
bbs_home_blog | uid | mediumint(8) unsigned | KEY
bbs_home_blogfield | uid | mediumint(8) unsigned  | KEY
bbs_home_class | uid | mediumint(8) unsigned | KEY
bbs_home_clickuser | uid | mediumint(8) unsigned | KEY
bbs_home_comment | uid | mediumint(8) unsigned |
\- | authorid | mediumint(8) unsigned | KEY
bbs_home_docomment | uid | mediumint(8) unsigned |
bbs_home_doing | uid | mediumint(8) unsigned | KEY
bbs_home_favorite | uid | mediumint(8) unsigned | KEY
bbs_home_feed | uid | mediumint(8) unsigned | KEY
bbs_home_feed_app | uid | mediumint(8) unsigned | KEY
bbs_home_follow | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_follow_feed | uid | mediumint(8) unsigned | KEY
bbs_home_follow_feed_archiver | uid | mediumint(8) unsigned | KEY
bbs_home_friend | uid | mediumint(8) unsigned | PRIMARY KEY
\- | fuid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_friend_request | uid | mediumint(8) unsigned | PRIMARY KEY
\- | fuid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_friendlog | uid | mediumint(8) unsigned | PRIMARY KEY
\- | fuid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_notification | uid | mediumint(8) unsigned | KEY
\- | authorid | mediumint(8) unsigned |
\- | from_id | mediumint(8) unsigned | KEY
bbs_home_pic | uid | mediumint(8) unsigned | KEY
bbs_home_poke | uid | mediumint(8) unsigned | PRIMARY KEY
\- | fromuid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_pokearchive | pokeuid | mediumint(8) unsigned | KEY
\- | uid | mediumint(8) unsigned |
\- | fromuid | mediumint(8) unsigned |
bbs_home_share | uid | mediumint(8) unsigned | KEY
\- | fromuid | mediumint(8) unsigned |
bbs_home_show | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_home_specialuser | uid | mediumint(8) unsigned | KEY
\- | opuid | mediumint(8) unsigned |
bbs_home_userapp | uid | mediumint(8) unsigned | KEY
bbs_home_userappfield | uid | mediumint(8) unsigned | KEY
bbs_home_visitor | uid | mediumint(8) unsigned | PRIMARY KEY
\- | vuid | mediumint(8) unsigned | PRIMARY KEY
bbs_hux_dzp_user | uid | mediumint(8) unsigned |
bbs_hux_dzp_userjp | uid | mediumint(8) unsigned |
bbs_mobile_wechat_authcode | uid | mediumint(8) unsigned |
bbs_moodwall | uid | mediumint(8) unsigned |
bbs_plugin_auction | uid | mediumint(8) unsigned | KEY
bbs_plugin_auction_message | uid | mediumint(8) unsigned |
bbs_plugin_auctionapply | uid | mediumint(8) unsigned | KEY
bbs_plugin_czrain_down | uid | mediumint(8) unsigned | KEY
bbs_portal_article_title | uid | mediumint(8) unsigned |
bbs_portal_attachment | uid | mediumint(8) unsigned |
bbs_portal_category | uid | mediumint(8) unsigned |
bbs_portal_category_permission | uid | mediumint(8) unsigned | KEY
bbs_portal_comment | uid | mediumint(8) unsigned |
bbs_portal_topic | uid | mediumint(8) unsigned |
bbs_portal_topic_pic | uid | mediumint(8) unsigned |
bbs_security_eviluser | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_security_failedlog | uid | mediumint(8) unsigned | KEY
bbs_threadlink_base | maker | mediumint(8) unsigned |
bbs_threadlink_link | authorid | mediumint(8) unsigned |
bbs_ucenter_feeds | uid | mediumint(8) unsigned | KEY
bbs_ucenter_friends | uid | mediumint(8) unsigned | KEY
\- | friendid | mediumint(8) unsigned | KEY
bbs_ucenter_mailqueue | touid | mediumint(8) unsigned |
bbs_ucenter_memberfields | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_ucenter_members | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_ucenter_newpm | uid | mediumint(8) unsigned | PRIMARY KEY
bbs_ucenter_pm_lists | authorid | mediumint(8) unsigned | KEY
bbs_ucenter_pm_members | uid | mediumint(8) unsigned | KEY
bbs_ucenter_pm_messages_0 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_1 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_2 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_3 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_4 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_5 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_6 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_7 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_8 | authorid | mediumint(8) unsigned |
bbs_ucenter_pm_messages_9 | authorid | mediumint(8) unsigned |
bbs_ucenter_protectedmembers | uid | mediumint(8) unsigned |
bbs_wq_links | uid | mediumint(8) unsigned |
bbs_xbigwheel_history | userid | int(11) |

# 摩尔吧

`mysql://192.168.0.81:3315/moore8`

event、offline、wish、message 相关表已不在使用

Moore8很多表使用了外键，需要先建一个临时ID做中转 INSERT INTO member (user_id) VALUES(2000000000);

Table | Field | Type | Memo
--- | --- | --- | ---
member | user_id | int(10) unsigned  | PRIMARY KEY
answer | user_id | int(10) unsigned  | FOREIGN KEY
answer_comment | user_id | int(10) unsigned  | FOREIGN KEY
answer_vote | user_id | int(10) unsigned  | FOREIGN KEY
app_user_favorites | user_id | int(10) unsigned  | 
app_user_tokens | user_id | int(10) unsigned  | PRIMARY KEY
course | owner_id | int(10) unsigned  | FOREIGN KEY
course_announcement | user_id | int(10) unsigned  | FOREIGN KEY
course_review | user_id | int(10) unsigned  | FOREIGN KEY
course_version | owner_id | int(10) unsigned  | 
course_version_Eagle | owner_id | int(10) unsigned  | 
favorites | user_id | int(10) unsigned  | FOREIGN KEY
file | user_id | int(10) unsigned  | FOREIGN KEY
instructor | user_id | int(10) unsigned  | FOREIGN KEY
instructor_individual | user_id | int(10) unsigned  | 
instructor_organization | user_id | int(10) unsigned  | 
instructor_profile | user_id | int(10) unsigned  | 
instructor_revenue_log | user_id | int(10) unsigned  | FOREIGN KEY
lecture_progress | user_id | int(10) unsigned  | FOREIGN KEY
notification | user_id | int(10) unsigned  | FOREIGN KEY
order | user_id | int(10) unsigned  | FOREIGN KEY
question | user_id | int(10) unsigned  | FOREIGN KEY
question_follower | user_id | int(10) unsigned  | FOREIGN KEY
read_announcement | user_id | int(10) unsigned  | FOREIGN KEY
special_ee_user | uid | int(10) unsigned  | 
special_user | user_id | int(10) unsigned  | 
sponsor_individual | user_id | int(10) unsigned  | PRIMARY KEY
sponsor_organization | user_id | int(10) unsigned  | PRIMARY KEY
sponsors_in_review | user_id | int(10) unsigned  | PRIMARY KEY
student | user_id | int(10) unsigned  | FOREIGN KEY
user_action_log | user_id | int(10) unsigned  | 
user_coupon | user_id | int(10) unsigned  | FOREIGN KEY
user_info | user_id | int(10) unsigned  | PRIMARY KEY
user_prize | user_id | int(10) unsigned  | FOREIGN KEY
yl_action_log | user_id | int(10) unsigned  | 
yl_captcha | user_id | int(10) unsigned  | 
yl_event | owner_id | int(10) unsigned  | 
yl_favorites | user_id | int(10) unsigned  | 
yl_notice | user_id | int(10) unsigned  | FOREIGN KEY
yl_order | user_id | int(10) unsigned  | 
yl_recommend_user | user_id | int(10) unsigned  | PRIMARY KEY
yl_signin | user_id | int(10) unsigned  | 
yl_signup | user_id | int(10) unsigned  | 
yl_user | user_id | int(10) unsigned  | 
yl_user_info | user_id | int(10) unsigned  | 
yl_user_tag | user_id | int(10) unsigned  | 
yl_vcard | user_id | int(10) unsigned  | PRIMARY KEY
yl_weixin_bound | user_id | int(15)  | 
yl_wx_wall | user_id | int(11)  | 