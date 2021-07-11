CentralFreeList是PageHeap与ThreadCache之间的桥梁，所有的ThreadCache都必须从CentralFreeList获取小对象。一个SizeClass对应一个CentralFreeList，故整个程序有85个不同的CentralFreeList。
### 结构
![W9HRKO.png](https://z3.ax1x.com/2021/07/11/W9HRKO.png)

Empty List是没有空闲小对象的Span

Non Empty List是存储还有空闲小对象的Span

Slot是一个缓存，存的是一次批量回收时的链表，因此这个Slot存的是具有相同长度的链表。Slot缓存小对象的大小对于每个SizeClass的CentralFreeList都是一样的，因此Slot能缓存的链表数量是不一样的（待证）。不过，SizeClass规定一次批量回收时的链表的总大小为64KB，最多32个，最少2个，因此即使链表数量是不一样，估计也是尽量的相近的。另外，slot实际上只是一个保存链表头尾的数组。
### 从PageHeap获取Span
1. TCmalloc在从PageHeap获取Span到CentralFreeList时，一次申请多个pege的span，以此来均摊申请span的时间。这个page数目由sizeclass来确定。
2. PageID到Span的映射记录到PageMap中。
2. 每次从PageHeap中获取Span后，需要将Span拆成连续的小对象并放到Span的freelist中。
3. 将Span放入到Non Empty List中。
### ThreadCache从CentralFreeList获取包含N个小对象的空闲链表
0. 如果N等于SizeClass规定一次批量回收的数量且Slot不为空，从Slot中取出链表，直接返回
1. 若Non Empty List为空，则从PageHeap获取Span。
2. 从Non Empty List的Span中获取小对象，freelist为空的Span从Non Empty List放到Empty List中
3. 这里有可能会取不够，但从Google的源码看就是这样子的。只有一开始Non Empty List为空的时候才申请Span。
4. 这里也可以改动成一定可以从CentralFreeList获得N个小对象，写个循环：如果小对象数目够了，停止从Non Empty List获取小对象；如果Non Empty List为空就申请Span。
### ThreadCache将包含N个小对象的链表归还到CentralFreeList
1. 如果N等于SizeClass规定一次批量回收的数量且Slot还不满，将链表存到Slot中，返回
2. 将小对象归还到对应Span的freelist中，如果Span的小对象没有被ThreadCache引用，则将该Span归还给PageHeap




