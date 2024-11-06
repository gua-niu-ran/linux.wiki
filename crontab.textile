1. crontab的命令形式

Usage:
 crontab [options] file
 crontab [options]
 crontab -n [hostname]

Options:
 -u <user>  define user
 -e         edit user's crontab
 -l         list user's crontab
 -r         delete user's crontab
 -i         prompt before deleting
 -n <host>  set host in cluster to run users' crontabs
 -c         get host in cluster to run users' crontabs
 -T <file>  test a crontab file syntax
 -s         selinux context
 -V         print version and exit
 -x <mask>  enable debugging

Default operation is replace, per 1003.2

2. crontab -e 例子

1 * * * * /rbq.sh  表示第一分钟（表示每小时的第一分钟）执行一次/rbq.sh脚本；这里默认格式会有6个参数，分别是 分 时 天 月 周 命令
"分"参数范围 0-59
"时"参数范围 0-23
"天"参数范围 1-31
"周"参数范围 0-7   0和7都代表星期天
"月"参数范围 0-11

时间周期的特殊字符表述：
* 表示任意时间
, 代表分隔时段的意思 比如每天的3点，6点执行任务： * 3,6 *　* * /rbq.sh
- 代表一段时间范围内 比如8点到12点之间，每小时的20分钟执行一次脚本 20 8-12 * * * /rbq.sh
/n 每隔n个单位的时间  比如 每隔50分钟执行一次 */50 * * * * /rbq.sh

3. crontab -e 编辑的配置文件会默认存在/car/spool/cron
例：
[root@localhost cron]# pwd
/var/spool/cron
[root@localhost cron]#_
[root@localhost cron]# ll -h
total 4.0K
-rw------- 1 root root 20 Nov  6 09:07 root
当前看到是root账号下生成的crontab 任务。



