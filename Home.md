# TCMalloc
TCMalloc是谷歌开发的内存管理算法，它可以对抗内存碎片，在多线程场景中快速分配内存，要比内置的malloc分配小对象时快。
其他模块请看：
**[PageHeap](https://github.com/bearcatat/tcmalloc/wiki/PageHeap)**
**[CentralFreeList](https://github.com/bearcatat/tcmalloc/wiki/CentralFreeList)**
**[ThreadCache](https://github.com/bearcatat/tcmalloc/wiki/ThreadCache)**
# Page
TCMalloc将虚拟内存分成一页页（Page）来管理，向系统申请和释放内存时都是用Page为单位。这里用的是每8kb为一页。每个Page都会有自己的PageId，一般是通过Page头地址右移13位得到。
# Span
Span为n个连续的Page。TCMalloc向系统申请到Page后，就会直接包装成Span。Span是通过PageHeap来管理的，具体可以看相应的[Wiki Page](https://github.com/bearcatat/tcmalloc/wiki/PageHeap)。Span可以分裂成小Span，也可以合并成一个大Span，比如4个页的Span可以分成两个2个页的Span。

Span的结构具体看对应的[WikiPage](https://github.com/bearcatat/tcmalloc/wiki/Span),而如何通过PageID知道所属的Span则请看[PageMap](https://github.com/bearcatat/tcmalloc/wiki/PageMap)。
# 对象
TCMalloc将不同空间大小的内存分配分为三种：
- 小对象分配[8B,256KB]
- 中对象分配(256KB,1MB)
- 大对象分配[1MB,)
## 中对象和大对象分配
中对象和大对象的大小是按Page对齐的，因此，中对象分配和大对象分配都是由PageHeap执行。两者分配过程都是相似的，只不过中对象储存在链表中，而大对象储存在set中。
在多线程操作中，每次分配都需要对PageHeap进行加锁，实际的效率和malloc相似。
## 小对象分配
TCMalloc将小对象的大小实际分成了86类，被称为SizeClass。这部分内容具体请看[SizeClass](https://github.com/bearcatat/tcmalloc/wiki/SizeClass)。

小对象是通过[ThreadCache](https://github.com/bearcatat/tcmalloc/wiki/ThreadCache)直接分配的。每个线程都有自己的ThreadCache，可以做到小对象直接分配，不用加锁。

那么ThreadCache是如何得到小对象呢？ThreadCache是通过CentralFreeList获得小对象的。CentralFreeList每个程序只有一个，所有ThreadCache共享。CentralFreeList负责通过PageHeap获得Span然后将Span分成小对象。很明显，CentralFreeList从PageHeap申请和归还Span以及向ThreadCache分配和回收小对象时都需要加锁。为了分摊这部分时间，ThreadCache都是批量向CentralFreeList申请和归还小对象的。具体请看[CentralFreeList](https://github.com/bearcatat/tcmalloc/wiki/CentralFreeList)和[ThreadCache](https://github.com/bearcatat/tcmalloc/wiki/ThreadCache)。

小对象分配的效率时明显高于malloc的，因为在大部分情况下，不需要在堆区搜索空闲块和多线程不需要加锁，只需要检查对应的freelist就行。