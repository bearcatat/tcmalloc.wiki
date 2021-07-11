# PageHeapAllocator
PageHeapAllocator，实际上是用FixedAllocator来称呼更适合，它用于分配存储一些Meta信息的内存对象，比如PageMap，Span的Meta信息。结构如下：
[![PageHeapAllocator](https://z3.ax1x.com/2021/07/11/W9Jbwt.png)](https://imgtu.com/i/W9Jbwt)
Free list是一个单链表，用于存储回收后的对象，并且用 对象的空间直接存储下一个内存空间的指针。（头插法）

Free area是未分配的内存空间。分配空间时，需要先检查Free list是否为空，如果不为空，则从Free list头部拿一个对象分配；否则从Free area分出合适的空间分配。
