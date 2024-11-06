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

1 * * * * /rbq.sh  1分钟执行一次/rbq.sh脚本；这里默认格式会有6个参数，分别是 分 时 天 月 周 命令
"分"参数范围 0-59
"时"参数范围 0-23
"天"参数范围 1-31
"周"参数范围 0-7   0和7都代表星期天
"月"参数范围 0-11



