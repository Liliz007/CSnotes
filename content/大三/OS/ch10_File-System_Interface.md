# 0. Intro

![](image/2026-12-03-15-19-00.png)

目标：
- To explain the function of file systems
- To describe the interfaces to file systems
- To discuss file-system design tradeoffs, including access methods, file sharing, file locking, and directory structures
- To explore file-system protection

# 1. 文件与文件系统

## 1.1 File System

def：控制数据如何在存储介质上存取的**方式(Way)**。包括
  - File naming
  - Where files are placed
  - Metadata（元数据），描述数据的数据
  - Access rules

>提供持久化的(Persistence)数据存储。

tmpfs：由于Flash读写次数（寿命）有限，为了减少一些读写次数，会在内存中安排一个tmpfs，存一些可以被进程们共享的数据。它是非持久化的，reboot之后内容不一定还在。

OS不负责解释文件系统，不然换OS了文件系统就没法用了。

## 1.2 File

**File：** 连续地址空间的用于数据表示的实体。可以是比特流、字节流、行等，取决于应用需要。

种类：注意，正常来说文件的种类取决于其内容，而非扩展名。（对于Linux，用的就是Magic Number来判断类型）
- Data:（无限）
  - numeric
  - character
  - binary
- Program:（有限）
  - Source
  - Object
  - Executable

### 1.2.1 File Structure

- 无结构：heap file，就是一堆bytes
- Simple record structure
  - Lines
  - Fixed length
  - Variable length
- Complex Structures
  - formatted documents
  - relocatable load file

>文件支持内容与形式相分离，如html文件在不同浏览器上渲染出不同外观

### 1.2.2 File Attributes

- Name
- Id：在一个file system中唯一标识一个文件的tag
- type
- location
- size
- protection
- Time,date,user identification

>这里有些属性是metadata

此外，还有一个重要的metadata是directory，它是树形的、磁盘驻留的结构，用来管理文件

# 2. directory & mounting

## 2.1 directory

目录：将file names转换成file control blocks，也就是说，支持通过文件名查找文件

![](image/2026-12-08-16-55-24.png)

![](image/2026-12-08-16-55-55.png)
- 分区(partition)包含文件和其目录
- 可以把每个分区看作一个文件系统。

### operations

- Search for a file
- Create a file
- Delete a file
- List a directory
- Rename a file
- Traverse the file system （遍历）– access every dir and file for backing up（备份）.

### 目录组织方式

目的:
- 高效
- 命名方便：允许文件们有同一名称、一个文件有多个名字
- 分组：按文件属性进行逻辑分组

#### Single Level

![](image/2026-12-08-17-07-03.png)

#### Two Level

![](image/2026-12-08-17-07-09.png)

#### Tree-Structured

![](image/2026-12-08-17-07-14.png)
- 叶节点是文件数据本身，中间节点都是目录。目录框中存的是文件控制块
- Each directory entry contains a bit defining the entry as file(0) or directory(1).
- Efficient searching
- Grouping Capability，分组能力。可以将相关的文件聚集到一个目录下，便于组织、查找
- Current directory (working directory)：确定之后，访问其下的文件就不用带这级以上的前缀名

#### Acyclic-Graph，无环图

不同的子树空间独立，如何让它们能共享特定空间？——无环图目录

![](image/2026-12-08-17-11-43.png)

#### General Graph

![](image/2026-12-08-17-29-05.png)

允许出现环路时就成为General Graph.它遍历时可能进入死循环

### Soft vs. Hard Link

> 这里在讨论一个文件可以有几个名字。下面用Unix中的inode来讨论，inode中存储文件的metadata和定位信息

![](image/2026-12-08-17-32-59.png)

- **hard link，硬链接：** 把多个目录项对应到同一个inode
  - 给同一个shared文件的inode增加一个目录项，名为hard。
  - 该inode维护一个ref_cnt，表示有多少硬链接指向它。
- **soft link，软链接：** 
  - 创建一个新的inode名为soft，该文件存shared文件的访问路径。
  - 之后访问soft就读出这条路径，再查一次目录访问到shared的inode。
  - > soft → 自己的 inode → 路径 shared → 查目录 → inode 42

这也就解释了为何soft可以悬空。因为它有独立的inode，删除shared之后只是soft文件存的路径失效了。

而对于hard，删除shared之后，只是删了这个目录项，inode的ref_cnt>0，所以inode和文件都还在，可以通过hard找到inode。

>目录项 shared ↘
>                inode 42 → 文件数据
>目录项 hard   ↗

- 之后重新创建shared，hard和shared就是分别两个文件了，彼此无关；而soft会重新生效（路径有效），查看时会输出新shared的内容

## 2.2 File-System Mounting（安装/挂载）

一个文件系统必须先安装/挂载再使用。安装的位置叫mount point（安装点）

![](image/2026-12-08-17-34-09.png)

![](image/2026-12-08-17-35-36.png)

原来user下自己的目录全部被隐藏。把这个新的unmount掉之后才会重新露出来。

loopback文件系统：把文件系统本身的一个partition/file mount到另一个目录下，从而便于修改

# 3. 文件操作、打开状态与访问方式

## 3.1 File Operations

![](image/2026-12-03-15-39-31.png)
- Truncate，截断
- Open(Fj)：把文件管理信息放入mem中。直到真正read/write才把文件加载进来
- Close(Fj)：把文件管理信息写回在disk里的directory

>对所有文件都有上述操作，只是对于不同类型的具体实现有所差别

对文件数据修改和文件名修改的区别：
- 前者改内容和metadata
- 后者只需要改“文件名->inode”的映射。（inode是描述文件的结构体，相当于metadata，它不存文件名和文件内容）

文件的写权限和删除权限是不一样的：
- 前者是对文件内容的修改
- 后者是对当前目录的修改

## 3.2 Open File

### 3.2.1 Open-file table，打开文件表

Per-process table：每个进程都有一个自己的打开文件表，用于管理其Open的所有文件

System-wide table：考虑被多个进程打开的file，维护一个系统全局的表，记录文件们的open count，当其减到0了才能全局关闭此文件

也就是说，管理信息要解耦，局部和整体信息分别维护

对于打开的文件，应维护以下信息：
![](image/2026-12-03-15-45-37.png)
- file-pointer：是文件内的读写头位置
- disk location：存了快速从disk中找到对应数据块的信息，就不用每次都去disk查inode找位置了

## 3.3 Access Methods

如何访问disk上的files？

![](image/2026-12-03-15-50-18.png)
- 磁带只支持顺序访问
- 磁盘能支持随机访问

代码示意：

Sequential Access:
```
read next
		write next 
		reset
		no read after last write
			(rewrite)
```

Direct(Random) Access:
```
read n
		write n
		position to n
			read next
			write next 
		rewrite n
```

Index Access：

![](image/2026-12-08-16-53-01.png)

# 4. 文件共享与保护

## 4.1 File Sharing

本地共享：multi-user system

![](image/2026-12-11-14-48-52.png)

远程共享：remote file system
- 服务器提供共享目录，客户端将其挂载到本地目录
- 客户端会把需要服务器处理的操作转换为网络请求

一致性语义：修改何时可见

| 模型 | A 写入后，B 什么时候能看到？ |
|---|---|
| **UNIX / UFS 语义** | 对同一个打开文件的写入，其他访问者可以立即看到。A 无须等到 `close`。 |
| **AFS 的会话语义（session semantics）** | A 关闭文件后，之后开启的会话可以看到修改。B 已经打开的会话可以继续看到旧版本。 |

## 4.2 Open-file Locking

由于是共享资源，这里可以用上之前讲的reader-writer lock

![](image/2026-12-03-15-48-57.png)

## 4.3 Protection

访问类型：R/W/X，读/写/执行

三类用户：owner，group，public

![](image/2026-12-08-17-46-36.png)

![](image/2026-12-08-17-48-07.png)
