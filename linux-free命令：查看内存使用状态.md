linux 命令格式：命令 【选项字段】 【参数】

free 命令用显示系统内存状态，包括系统物理内存，虚拟内存（swap交换分区），共享内存和系统缓存的使用情况，其输出和top命令的内存部分非常相似。
[root@VM-4-15-centos ~]# free -m
              total        used        free      shared  buff/cache   available
Mem:           1837         176        1195           0         465        1499
Swap:             0           0           0

第一行显示的是各个列的列表头信息，各自的含义如下所示：
total 是总内存数；
used 是已经使用的内存数；
free 是空闲的内存数；
shared 是多个进程共享的内存总数；
buffers 是缓冲内存数；
cached 是缓存内存数。
available 





[root@VM-4-15-centos ~]# free --help

Usage:
 free [options]

Options:
 -b, --bytes         show output in bytes         #以bytes显示内存
 -k, --kilo          show output in kilobytes     #以kilobytes显示内存
 -m, --mega          show output in megabytes     #以兆字节显示内存
 -g, --giga          show output in gigabytes     #以G字节显示内存
     --tera          show output in terabytes     #以T
     --peta          show output in petabytes     #以P
 -h, --human         show human-readable output   #以人类方便的方式显示内存
     --si            use powers of 1000 not 1024  #使用1000为单位而不是1024
 -l, --lohi          show detailed low and high memory statistics     #以静态的方式展示最低和最高的内存使用
 -t, --total         show total for RAM + swap    #总共的内存
 -s N, --seconds N   repeat printing every N seconds  #根据指定的间隔时间，持续显示内存使用情况
 -c N, --count N     repeat printing N times, then exit       #重复打印n次内存
 -w, --wide          wide output                  #宽输出

     --help     display this help and exit
 -V, --version  output version information and exit

For more details see free(1).



