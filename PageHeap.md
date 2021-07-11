PageHeap是一个管理Span的类，用于从用户和Central FreeList中分配和回收Span。大对象和中对象的分配和回收都是PageHeap处理的。
### 结构
PageHeap结构如下：

![W9RTXR.png](https://z3.ax1x.com/2021/07/11/W9RTXR.png)

包含1到127个Page的空闲Span都储存在对应的链表中，包含大于127个Page的空闲Span则用set进行储存。
### 分配包含n个Page的Span
1. 如果n<=127，以n到127的空闲列表顺序查找空闲Span，同一个Page数目的先检查NORMAL链表中的。如果在链表中找不到就从SpanSet中找，同样时先检查NORMAL set里的；如果n>127直接找SpanSet中的空闲Span。找到空闲Span的话分割Span并返回对应的Span。
2. 如果找不到空闲Span，将所有标记位NORMAL的空闲Span释放，与相邻的标记为RETURNED的Span合并，并放到对应的RETURNED list或者RETURNED set中。
3. 进行步骤1，如果还找不到，就只能从系统申请合适的内存空间，并返回对应的Span。
4. 注意，返回的Span必须变成USED状态。

### 回收包含n个Page的Span
1. 将Span的状态改为NORMAL
2. 合并相邻相同状态的Span
3. 储存到对应的List或者Set中。

### 释放Span
释放Span实际上是将对应的内存空间标记为MADV_FREE，并且Span的状态从NORMAL改成RETURNED。
这个过程只发生在两个地方：
1. 分配Span，第一次检查空闲Span后找不到空闲Span，则需要将所有NORMAL的SPAN合并到RETURNED中。
2. 回收Span：回收r个Span时释放1个Span，这里r=100。并且释放Span时采用Round Robin的方式释放，即如果该链表释放了一个Span，那么下一次释放将在下一个链表进行。具体可以看`ReleaseAtLeastSpan`的实现。