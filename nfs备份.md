```
#database backup 
0 2 * * *  /bin/bash /pub/scripts/dbbackup/backupinit.sh 2>&1 >/dev/null
*/5 * * * * /bin/bash /root/check_top.sh 2>&1 >/dev/null
0 3 * * *  /bin/bash /pub/scripts/confbackup/backup-vhosts-config.sh  2>&1 >/dev/null
1 4 * * * /bin/bash  /pub/scripts/dbbackup/remotebackup_daily.sh  2>&1 >/var/log/remotebackup_daily.log
1 5 * * 6 /bin/bash  /pub/scripts/dbbackup/remotebackup_weekly.sh  2>&1 >/var/log/remotebackup_weekly.log
#rsync backup, nfs data
#cndzz_eeboard_datasheet5_log
*/15 * * * * /bin/bash /pub/scripts/rsync/rsynccndzz.sh  2>&1 >/dev/null
#eefocus
*/10 * * * * /bin/bash /pub/scripts/rsync/rsynceefocus.sh 2>&1 >/dev/null
#rsyncaccount
*/10 * * * * /bin/bash /pub/scripts/rsync/rsyncaccount.sh 2>&1 >/dev/null
#rsyncarticle
*/10 * * * * /bin/bash /pub/scripts/rsync/rsyncarticle.sh 2>&1 >/dev/null
#rsynchosting
*/20 * * * * /bin/bash /pub/scripts/rsync/rsynchosting.sh 2>&1 >/dev/null
#rsyncpisupport
*/20 * * * * /bin/bash /pub/scripts/rsync/rsyncpisupport.sh 2>&1 >/dev/null
#rsyncgg
*/20 * * * * /bin/bash /pub/scripts/rsync/rsyncgg.sh 2>&1 >/dev/null
#rsyncjob
*/15 * * * * /bin/bash /pub/scripts/rsync/rsyncjob.sh 2>&1 >/dev/null
#rsyncmoore8
*/15 * * * * /bin/bash /pub/scripts/rsync/rsyncmoore8.sh 2>&1 >/dev/null
#rsyncinfineon-ecosystem
45 2 * * * /bin/bash /pub/scripts/rsync/rsyncinfineon-ecosystem.sh 2>&1 >/dev/null
#rsyncinfineon-ecosystem-account
20 3 * * * /bin/bash /pub/scripts/rsync/rsyncinfineon-ecosystem-account.sh 2>&1 >/dev/null

#ntp server
13 5,9,14,19 * * * /usr/sbin/ntpdate  ntp.sjtu.edu.cn  && hwclock -w

#delete php-session
15 1 * * * /bin/bash /data/vhosts/passport/delete_php-session.sh 2>&1 >/dev/null

#uptime
*/5 * * * * uptime >>/data/uptime_21.log
```

#delete cache
#00 23 * * * /bin/bash /data/vhosts/main.eefocus.com/main.eefocus.com/var/delete_cache.sh 2>&1 >/dev/null