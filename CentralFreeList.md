CentralFreeList是PageHeap与ThreadCache之间的桥梁，所有的ThreadCache都必须从CentralFreeList获取小对象。
### 结构
![W9HRKO.png](https://z3.ax1x.com/2021/07/11/W9HRKO.png)

Empty List是存储还有空闲小对象的Span

Non Empty List是没有空闲小对象的Span

Slot是一个缓存，存的是一次批量回收时的链表，因此这个Slot存的是具有相同长度的链表。Slot缓存小对象的大小对于每个SizeClass的CentralFreeList都是一样的，因此Slot能缓存的链表数量是不一样的（待证）。不过，SizeClass规定一次批量回收时的链表的总大小为64KB，因此即使链表数量是不一样，估计也是相近的。另外，slot实际上只是一个保存链表头尾的数组。
### 从PageHeap获取Span
由于SizeClass规定了


