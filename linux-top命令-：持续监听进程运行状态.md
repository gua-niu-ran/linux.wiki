top命令可以持续的监听进程的运行状态，而且还提供了一个交互界面，用户可以根据自己需求，人性化的定制自己的输出，更清楚的了解进程的运行状态

top 命令的基本格式：
[root@VM-4-15-centos ~]# top 【选项字】
[root@VM-4-15-centos ~]# top

[root@VM-4-15-centos ~]# top --help
top: inappropriate '-help'
Usage:
  top -hv | -bcHiOSs -d secs -n max -u|U user -p pid(s)  -w [cols]

-d 秒数：指定 top 命令每隔几秒更新。默认是 3 秒；
-b：使用批处理模式输出。一般和"-n"选项合用，用于把 top 命令重定向到文件中；
-n 次数：指定 top 命令执行的次数。一般和"-n"选项合用；
-p 进程PID：仅查看指定 ID 的进程；
-s：使 top 命令在安全模式中运行，避免在交互模式中出现错误；
-u 用户名：只监听某个用户的进程；
-w 字符宽度：按列输出多少字符的内容.

top的运行结果：
[root@VM-4-15-centos ~]# top
top - 09:58:58 up 2 days, 10:30,  1 user,  load average: 0.04, 0.04, 0.05
Tasks:  92 total,   2 running,  90 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.3 us,  0.3 sy,  0.0 ni, 99.3 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
KiB Mem :  1882008 total,  1006804 free,   182800 used,   692404 buff/cache
KiB Swap:        0 total,        0 free,        0 used.  1526972 avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S %CPU %MEM     TIME+ COMMAND                                                                                                                                                                                              
 1046 root      20   0   51136   1112    772 R  1.0  0.1  54:27.95 rshim                                                                                                                                                                                                
 1848 root      20   0  678116  12472   2420 S  0.3  0.7  15:20.19 barad_agent                                                                                                                                                                                          
13032 root      20   0  163152   2248   1564 R  0.3  0.1   0:00.01 top                                                                                                                                                                                                  
    1 root      20   0   44620   3932   2596 S  0.0  0.2   0:24.46 systemd                                                                                                                                                                                              
    2 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kthreadd                                                                                                                                                                                             
    4 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kworker/0:0H                                                                                                                                                                                         
    6 root      20   0       0      0      0 S  0.0  0.0   0:07.08 ksoftirqd/0                                                                                                                                                                                          
    7 root      rt   0       0      0      0 S  0.0  0.0   0:00.00 migration/0                                                                                                                                                                                          
    8 root      20   0       0      0      0 S  0.0  0.0   0:00.00 rcu_bh                                                                                                                                                                                               
    9 root      20   0       0      0      0 S  0.0  0.0   0:12.22 rcu_sched                                                                                                                                                                                            
   10 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 lru-add-drain                                                                                                                                                                                        
   11 root      rt   0       0      0      0 S  0.0  0.0   0:00.65 watchdog/0                                                                                                                                                                                           
   13 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kdevtmpfs                                                                                                                                                                                            
   14 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 netns                                                                                                                                                                                                
   15 root      20   0       0      0      0 S  0.0  0.0   0:00.03 khungtaskd                                                                                                                                                                                           
   16 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 writeback                                                                                                                                                                                            
   17 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kintegrityd                                                                                                                                                                                          
   18 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 bioset                                                                                                                                                                                               
   19 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 bioset                                                                                                                                                                                               
   20 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 bioset                                                                                                                                                                                               
   21 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kblockd                                                                                                                                                                                              
   22 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 md                                                                                                                                                                                                   
   23 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 edac-poller                                                                                                                                                                                          
   24 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 watchdogd                                                                                                                                                                                            
   30 root      20   0       0      0      0 S  0.0  0.0   0:00.00 kswapd0                                                                                                                                                                                              
   31 root      25   5       0      0      0 S  0.0  0.0   0:00.00 ksmd                                                                                                                                                                                                 
   32 root      39  19       0      0      0 S  0.0  0.0   0:00.64 khugepaged                                                                                                                                                                                           
   33 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 crypto                                                                                                                                                                                               
   41 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kthrotld                                                                                                                                                                                             
   43 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kmpath_rdacd                                                                                                                                                                                         
   44 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kaluad                                                                                                                                                                                               
   45 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 kpsmoused                                                                                                                                                                                            
   46 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 ipv6_addrconf                                                                                                                                                                                        
   59 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 deferwq                                                                                                                                                                                              
  101 root      20   0       0      0      0 S  0.0  0.0   0:00.69 kauditd                                                                                                                                                                                              
  193 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 iscsi_eh                                                                                                                                                                                             
  245 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 ata_sff                                                                                                                                                                                              
  251 root      20   0       0      0      0 S  0.0  0.0   0:00.00 scsi_eh_0                                                                                                                                                                                            
  252 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 scsi_tmf_0                                                                                                                                                                                           
  253 root      20   0       0      0      0 S  0.0  0.0   0:00.00 scsi_eh_1                                                                                                                                                                                            
  254 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 scsi_tmf_1                                                                                                                                                                                           
  259 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 ttm_swap                                                                                                                                                                                             
  267 root       0 -20       0      0      0 S  0.0  0.0   0:07.41 kworker/0:1H                                                                                                                                                                                         
  278 root      20   0       0      0      0 S  0.0  0.0   0:10.91 jbd2/vda1-8                                                                                                                                                                                          
  279 root       0 -20       0      0      0 S  0.0  0.0   0:00.00 ext4-rsv-conver                                                                                                                                                                                      
  365 root      20   0  158752  91048  90716 S  0.0  4.8   0:23.03 systemd-journal                                                                                                                                                                                      
  389 root      20   0  117692   1264    948 S  0.0  0.1   0:00.00 lvmetad                                                                                                                                                                                              
  394 root      20   0   46644   2060   1352 S  0.0  0.1   0:00.04 systemd-udevd 
以上为top命令的输出：top命令的输出是动态的，默认每隔3秒刷新一次。命令输出主要分为两部分：
1.第一部分是前五行，显示的是整个系统的资源使用状况，我们就是通过这些输出来判断服务器的资源使用状态的；
2.第二部分从第六行开始，显示的是系统中进程的信息；

1.第一行显示任务队列信息

09:58:58 系统当前时间
up 2 days, 10:30 系统当前运行的时间
1 user 当前登陆了1一个用户
load average: 0.04, 0.04, 0.05 系统在之前1分钟，5分钟，15分钟的平均负载.如果 CPU 是单核的，则这个数值超过 1 就是高负载：如果 CPU 是四核的，则这个数值超过 4 就是高负载 （这个平均负载完全是依据个人经验来进行判断的，一般认为不应该超过服务器 CPU 的核数）

2.第二行为进程信息

Tasks:  92 total 系统总共92个进程
2 running 运行了两个进程  
90 sleeping 90个处于睡眠状态
0 stopped 正在停止的进程数
0 zombie  僵尸进程数，如果不是0，需要手工检查僵尸进程

3.第三行为CPU信息

%Cpu(s):  0.3 us 用户进程占用的百分比
0.3 sy 系统占用的CPU百分比
0.0 ni 改变过优先级的用户进程占用的CPU百分比
99.3 id 空闲CPU占用的CPU百分比
0.0 wa 等待输入输出的进程占用的CPu百分比
0.0 hi 硬中断请求服务占用的CPU百分比
0.0 si 软中断占用的CPU百分比
0.0 st st（steal time）以为虚拟时间百分比，就是当有虚拟机时，虚拟CPU等待实际CPU的时间百分比

4.第四行为物理内存信息

KiB Mem :  1882008 total 物理内存的总量，单位为KB
1006804 free 未使用的内存   
182800 used 已使用的内存
692404 buff/cache 缓冲区的内存数量

5.第五行为交换内存（swap）信息
KiB Swap: 0 total 总共的swap内存的总量
0 free 空闲交换分区的大小       
0 used 已使用的交换分区的大小
1526972 avail Mem 表示可用的总的存储（包括物理内存和swap）

我们通过 top 命令的第一部分就可以判断服务器的健康状态。如果 1 分钟、5 分钟、15 分钟的平均负载高于 1，则证明系统压力较大。如果 CPU 的使用率过高或空闲率过低，则证明系统压力较大。如果物理内存的空闲内存过小，则也证明系统压力较大。

这时，我们就应该判断是什么进程占用了系统资源。如果是不必要的进程，就应该结束这些进程；如果是必需进程，那么我们该増加服务器资源（比如増加虚拟机内存），或者建立集群服务器。

我们还要解释一下缓冲（buffer）和缓存（cache）的区别：
缓存（cache）是在读取硬盘中的数据时，把最常用的数据保存在内存的缓存区中，再次读取该数据时，就不去硬盘中读取了，而在缓存中读取。
缓冲（buffer）是在向硬盘写入数据时，先把数据放入缓冲区,然后再一起向硬盘写入，把分散的写操作集中进行，减少磁盘碎片和硬盘的反复寻道，从而提高系统性能。
简单来说，缓存（cache）是用来加速数据从硬盘中"读取"的，而缓冲（buffer）是用来加速数据"写入"硬盘的。


再来看 top 命令的第二部分输出，主要是系统进程信息，各个字段的含义如下：
PID：进程的 ID。
USER：该进程所属的用户。
PR：优先级，数值越小优先级越高。
NI：优先级，数值越小、优先级越高。
VIRT：该进程使用的虚拟内存的大小，单位为 KB。
RES：该进程使用的物理内存的大小，单位为 KB。
SHR：共享内存大小，单位为 KB。
S：进程状态。
%CPU：该进程占用 CPU 的百分比。
%MEM：该进程占用内存的百分比。
TIME+：该进程共占用的 CPU 时间。
COMMAND：进程的命令名。

这部分和 ps 命令的输出比较类似，只是如果在终端执行 top 命令，则不能看到所有的进程，而只能看到占比靠前的进程。

如果在操作终端执行 top 命令，则并不能看到系统中所有的进程，默认看到的只是 CPU 占比靠前的进程。如果我们想要看到所有的进程，则可以把 top 命令的执行结果重定向到文件中。不过 top 命令是持续运行的，这时就需要使用 "-b" 和 "-n" 选项了。具体命令如下：
[root@VM-4-15-centos ~]# top -bn 1 >/home/top1.log







