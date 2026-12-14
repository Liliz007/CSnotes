# 0. Objectives

- To describe the details of implementing local file systems and directory structures
- To discuss block allocation and free-block algorithms and trade-offs

# 1. Layered File System

![](image/2026-12-10-14-38-10.png)
- logical file system：管理metadata、权限
- file-organization module：把逻辑地址翻译成物理地址；空闲块的管理（分配）
- basic file system：接受通用访存指令，管理buffer，安排I/O请求的执行顺序
- I/O control：最底层，将访存指令转为底层的硬件指令；处理设备执行完成通知

# 2. File-System Implementation

FS的数据结构：这里只涉及到管理用的数据
- 磁盘中的persistence的结构们
- 内存中volatile的结构们。

## 2.1 Disk Structures

- Boot control block (per volume)：存放启动系统所需的信息/代码。
  - 如果不从这个盘启动，这个块也可以没有
- Volume control block (superblock in Linux)：卷控制块（每卷一个），存整个FS的管理信息。
  - 挂载时通过它理解此卷布局
- Directory structure per file system：FS的目录。
- Per-file FCB (inode in Linux)：文件控制块。每个文件、每个目录都有自己的文件控制块。
  - 这里inode是一个磁盘数据结构。
  - 不存文件名。（文件名存在目录中，作为目录entry的key）

FCB示意图：
![](image/2026-12-10-14-56-15.png)

## 2.2 In-memory Structures

- In-memory mount table about each mounted volume：挂载表，记录当前FS下安装的所有FS/partition的信息
- Directory cache for recently accessed directories：由于目录是树状的，访问entry时要遍历。因此可以把最近访问的entry存到cache里
- System-wide open-file table：整个系统层面的打开文件表。存被多进程打开的file并维护其ref_cnt等
- Per-process open-file table：单个进程的打开文件表，记录访问file中的读写头位置等

## 2.3 Open 和 Read 的过程

>下图中，a是open，b是read
![](image/2026-12-10-14-59-42.png)

open的过程：
- 按路径找目录entry，若已经在mem里就直接用
- 若不在，则去disk读入所需的directory structure，再通过这个目录项找到对应的FCB
- 将文件记录到打开文件表中，open的返回值就是本文件在打开表中的index（也就是文件描述符fd）

read的过程：
- 按照fd查本进程打开表，再顺着查到系统级打开表
- 根据系统级记录关联到的FCB找到对应数据块并读取之

## 2.4 Virtual File Systems (VFS)

为了避免对每种FS都设计一套操作，我们使用一种面向对象的FS——VFS。它是一种抽象设计，为app提供统一的接口。这样，底层mount上不同的FS，都可以兼容。

在上述的层级划分中，VFS属于file-organization层。它是In-memory的。

![](image/2026-12-10-15-11-47.png)

通过`vfs_write()`来调用不同FS的操作。

VFS的数据结构：(In-memory)

![](image/2026-12-10-15-18-21.png)
- inode obj：是VFS在mem中对这个文件的表示
- file obj：描述一次打开。打开多次就有多个file obj，并且可以有不同的权限、读写位置等

# 3. Directory Implementation

目录也是一个文件。可以用线性列表/hash table实现
![](image/2026-12-10-15-25-19.png)

# 4. Allocation Methods

文件的逻辑结构：（王道P257）
- 无结构（流式）：由字节流组成
- 有结构（记录式）：记录又分定长和变长
  - 顺序：记录一个接一个顺序排列
  - 索引：为记录建索引表
  - 索引顺序：划分为多个记录块，每块的首记录记录到索引表中
  - hash file
文件的物理结构：（也就是allocation method）

## 4.1 Contiguous，连续分配

每个文件占用一些连续的块。FCB中存starting location（块号）和length（块数）即可

支持随机访问。通过offset访问即可。

跟进程内存分配一样，连续分配容易导致外部碎片。并且file size是fixed的，不够灵活。

VA转换为PA：512是block size，Q是商（块号），R是余数（block offset）
![](image/2026-12-10-15-34-41.png)

### 加强版：Extent-Based System

一个Extent（片）包含若干个连续block.通过Extent Record进行转换：

L(0,3)-P(100,103) => (0,100,4). 位置对应并记录大小。另外，前面的Extent中会存下一个Extent的指针，构成链表。

## 4.2 Linked，链表分配

### （1）隐式链接

把block按照链表的方式组织。见下图，目录项中有第一和最后一块的指针，中间的指针对用户透明

>（其实上面说的Extent介于Contiguous和Linked之间）

![](image/2026-12-10-15-40-48.png)

- 优点：
  - 灵活
- 缺点：
  - 不支持random access，只能从头遍历
  - 如果一个link失效，文件内容就无法访问了

地址转换逻辑跟Contiguous一样，不过是按链表找第Q个块。

### （2）显式链接

File-Allocation Table,FAT：将中间链接的指针也存到内存的一张表中，也就是FAT

可以先用FAT找到对应的block再去disk读，而不用把每个block都读一遍来获取link指针。

![](image/2026-12-11-15-59-57.png)

可靠性的问题：同样的，如果中间有链断了，就访不了那部分文件内容了。

可以用-1表示当前是本文件的末尾块；用-2表示本块空闲。

## 4.3 Indexed，索引分配

### （1）单级索引

![](image/2026-12-10-15-50-52.png)

打开某文件时，没必要把整个FAT都读入mem中，而只用读该文件对应的Blocks即可。

为每个file在disk中分配一个索引块，专门记录用到的block号。这样目录项中存这个索引块号就行了（见上图）

缺点：每个文件都有一个索引块，当文件很小时，只有几个块，浪费了索引块的存储空间。

### （2）多级索引

![](image/2026-12-14-16-11-08.png)

类似于页表。

### （3）混合索引

![](image/2026-12-14-16-11-41.png)

- 小型文件：适合直接在FCB中存每个block的addr（直接寻址）
- 中型文件：存其索引块的地址（一次间址）
- 大型文件：存根索引的地址（多次间址）

# 5. Free-Space Management

# 6. Efficiency and Performance
