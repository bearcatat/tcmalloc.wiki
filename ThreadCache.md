ThreadCache是用于分配小对象的类，每个线程各一个，这样子分配小对象是就不需要加锁了，配合批量申请和批量回收，极大的加快了小对象分配的速度。这应该是整个TcMalloc最复杂的一个类
### 结构
![WCPUHI.png](https://z3.ax1x.com/2021/07/11/WCPUHI.png)
在ThreadCache中，每个SizeClass都有对应的FreeList。所有线程的ThreadCache都会组成一个双向链表。
### 初始化与销毁
使用TLS和TSD使得每个线程都有一个各自的ThreadCache，并且可以在结束时销毁ThreadCache。
### 分配小对象
若对应的SizeClass的freelist不空，则返回小对象。

若freelist为空，从CentralFreeList获取SizeClass规定的数目的小对象。
### 回收小对象
将小对象回收到对应的freelist中。

若freelist大于最大长度则该freelist进行空闲对象回收

若该ThreadCache的空闲大小大于max_size，则对所有的freelist进行空闲对象回收。
### 窃取制度
TCmalloc中所有ThreadCache的空闲大小总和是有上限，当空闲大小大于ThreadCache的max_size时，除了进行空闲对象回收时，也会增加max_size。一旦所有ThreadCahce的max_size总和大于上限，则会向其他ThreadCache窃取max_size。同样窃取也是采取Robin-Round的方式进行。
### freelist最大长度
freelist的最大长度时会变的，当从ThreadCache获取小对象或者向ThreadCache回收小对象时都会相应变大或者变小一个批量。

freelist一开始的最大长度会设为1，然后通过慢启动慢慢增长到1.

当freelist小于SizeClass一次移动的数目，则每次无论分配还是回收小对象都会慢启动，最大长度+1
### 空闲对象回收
- 若freelist大于最大长度则该freelist进行空闲对象回收：向该freelist回收一个批量的小对象。
= 若该ThreadCache的空闲大小大于max_size，则会对所有freelist回收(上次回收到现在的最小长度/2)的小对象。