# 0. Intro

![](image/2026-12-03-15-19-00.png)

目标：
- To explain the function of file systems
- To describe the interfaces to file systems
- To discuss file-system design tradeoffs, including access methods, file sharing, file locking, and directory structures
- To explore file-system protection

# 1. File Concept

## 1.1 File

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

### File Structure

- 无结构：heap file，就是一堆bytes
- Simple record structure
  - Lines
  - Fixed length
  - Variable length
- Complex Structures
  - formatted documents
  - relocatable load file

>文件支持内容与形式相分离，如html文件在不同浏览器上渲染出不同外观

### File Attributes

- Name
- Id：在一个file system中唯一标识一个文件的tag
- type
- location
- size
- protection
- Time,date,user identification

>这里有些属性是metadata

此外，还有一个重要的metadata是directory，它是树形的、磁盘驻留的结构，用来管理文件

## 1.2 File System

def：控制数据如何在存储介质上存取的**方式(Way)**。包括
  - File naming
  - Where files are placed
  - Metadata（元数据），描述数据的数据
  - Access rules

>提供持久化的(Persistence)数据存储。

tmpfs：由于Flash读写次数（寿命）有限，为了减少一些读写次数，会在内存中安排一个tmpfs，存一些可以被进程们共享的数据。它是非持久化的，reboot之后内容不一定还在。

OS不负责解释文件系统，不然换OS了文件系统就没法用了。



## 1.3 File Operations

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

## 1.4 Open File

### Open-file table，打开文件表

Per-process table：每个进程都有一个自己的打开文件表，用于管理其Open的所有文件

System-wide table：考虑被多个进程打开的file，维护一个系统全局的表，记录文件们的open count，当其减到0了才能全局关闭此文件

也就是说，管理信息要解耦，局部和整体信息分别维护

对于打开的文件，应维护以下信息：
![](image/2026-12-03-15-45-37.png)
- 第三个是？？

### Open-file Locking

由于是共享资源，这里可以用上之前讲的reader-writer lock

![](image/2026-12-03-15-48-57.png)

# 2. Access Methods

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

# 3. Directory Structure

目录：将file names转换成file control blocks，也就是说，支持通过文件名查找文件

![](image/2026-12-08-16-55-24.png)

![](image/2026-12-08-16-55-55.png)
- 分区(partition)包含文件和其目录
- 可以把每个分区看作一个文件系统。

## 目录相关操作

- Search for a file
- Create a file
- Delete a file
- List a directory
- Rename a file
- Traverse the file system （遍历）– access every dir and file for backing up（备份）.

## 目录组织方式

目的:
- 高效
- 命名方便：允许文件们有同一名称、一个文件有多个名字
- 分组：按文件属性进行逻辑分组

### Single Level 

![](image/2026-12-08-17-07-03.png)

### Two Level

![](image/2026-12-08-17-07-09.png)

### Tree-Structured

![](image/2026-12-08-17-07-14.png)
- 叶节点是文件数据本身，中间节点都是目录。目录框中存的是文件控制块
- Each directory entry contains a bit defining the entry as file(0) or directory(1).
- Efficient searching
- Grouping Capability？？
- Current directory (working directory)：确定之后，访问其下的文件就不用带这级以上的前缀名
  
### Acyclic-Graph，无环图

不同的子树空间独立，如何让它们能共享特定空间？——无环图目录

![](image/2026-12-08-17-11-43.png)
- **hard link，硬链接：**
  - 创建一个文件hard，指向已有文件shared的内容。
  - 该文件块维护一个ref_cnt，表示有多少硬链接指向它
- **soft link，软链接：** 创建一个文件soft，存shared的访问路径。之后访问soft就访问到了shared的内容。
- 如果把shared删掉，hard指向的还在，而通过路径访问的soft就变成了dangling pointer（悬空指针），访问不了了。
  - 之后重新创建shared，hard和shared是分别两个文件了，彼此无关；而soft会重新生效，查看时会输出新shared的内容

![](image/2026-12-08-17-32-59.png)

### General Graph

![](image/2026-12-08-17-29-05.png)

允许出现环路时就成为General Graph.它遍历时可能进入死循环

# 4. File-System Mounting（安装/挂载）

一个文件系统必须先安装/挂载再使用。安装的位置叫mount point（安装点）

![](image/2026-12-08-17-34-09.png)

![](image/2026-12-08-17-35-36.png)

原来user下自己的目录全部被隐藏。把这个新的unmount掉之后才会重新露出来。

loopback文件系统：把文件系统本身的一个partition/file mount到另一个目录下，从而便于修改

# 5. File Sharing


# 6. Protection

访问类型：R/W/X，读/写/执行

三类用户：owner，group，public

![](image/2026-12-08-17-46-36.png)

![](image/2026-12-08-17-48-07.png)