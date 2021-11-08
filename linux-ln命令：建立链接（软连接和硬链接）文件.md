[root@VM-4-15-centos ~]# ln [选项] 源文件 目标文件

ext4 文件系统会把分区主要分为两大部分（暂时不提超级块）：小部分用于保存文件的 inode (i 节点）信息；剩余的大部分用于保存 block 信息。

inode 的默认大小为 128 Byte，用来记录文件的权限（r、w、x）、文件的所有者和属组、文件的大小、文件的状态改变时间（ctime）、文件的最近一次读取时间（atime）、文件的最近一次修改时间（mtime）、文件的数据真正保存的 block 编号。每个文件需要占用一个 inode。大家如果仔细查看，就会发现 inode 中是不记录文件名的，那是因为文件名记录在文件所在目录的 block 中。

block 的大小可以是 1KB、2KB、4KB，默认为 4KB。block 用于实际的数据存储，如果一个 block 放不下数据，则可以占用多个 block。例如，有一个 10KB 的文件需要存储，则会占用 3 个 block，虽然最后一个 block 不能占满，但也不能再放入其他文件的数据。这 3 个 block 有可能是连续的，也有可能是分散的。

由此，我们可以知道以下 2 个重要的信息：
每个文件都独自占用一个 inode，文件内容由 inode 的记录来指向；
如果想要读取文件内容，就必须借助目录中记录的文件名找到该文件的 inode，才能成功找到文件内容所在的 block 块；

了解了 Linux 系统底层文件的存储状态后，接下来学习 ln 命令。

ln 命令用于给文件创建链接，根据 Linux 系统存储文件的特点，链接的方式分为以下 2 种：
软链接：类似于 Windows 系统中给文件创建快捷方式，即产生一个特殊的文件，该文件用来指向另一个文件，此链接方式同样适用于目录。
硬链接：我们知道，文件的基本信息都存储在 inode 中，而硬链接指的就是给一个文件的 inode 分配多个文件名，通过任何一个文件名，都可以找到此文件的 inode，从而读取该文件的数据信息。

硬链接类似复制文件。
软连接：
[root@VM-4-15-centos test]# ln -s /home/test/test.log /home/
[root@VM-4-15-centos home]# ll
total 80
-rw-r--r-- 1 root       root        6558 Aug 27 20:41 history.txt
drwx------ 5 lighthouse lighthouse  4096 Aug 27 15:27 lighthouse
drwxr-xr-x 2 root       root        4096 Nov  8 13:21 rbq.txt
drwxr-xr-x 2 root       root        4096 Nov  8 13:19 test
lrwxrwxrwx 1 root       root          19 Nov  8 13:23 test.log -> /home/test/test.log
-rw-r--r-- 1 root       root        7486 Nov  8 11:09 top1.log
-rw-r--r-- 1 root       root        7255 Nov  8 09:15 top.log
-rw-r--r-- 1 root       root       41248 Nov  8 09:15 top.txt

软连接文件的源文件必须写成绝对路径，否则软连接文件会报错。
