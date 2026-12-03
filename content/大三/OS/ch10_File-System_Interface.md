# 0. Intro

![](image/2026-12-03-15-19-00.png)

目标：
- To explain the function of file systems
- To describe the interfaces to file systems
- To discuss file-system design tradeoffs, including access methods, file sharing, file locking, and directory structures
- To explore file-system protection

# 1. File Concept

## 1.1 File

**File：** 连续地址空间的用于数据表示的实体。可以是比特流、字节流、行等，取决于应用需要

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

## 1.3 File Operations

![](image/2026-12-03-15-39-31.png)
- Truncate，截断
- Open(Fj)：把文件管理信息放入mem中。直到真正read/write才把文件加载进来
- Close(Fj)：把文件管理信息写回在disk里的directory

>对所有文件都有上述操作，只是对于不同类型的具体实现有所差别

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


# 3. Directory Structure


# 4. File-System Mounting


# 5. File Sharing


# 6. Protection