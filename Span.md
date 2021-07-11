TCmalloc的Span实际上就是连续的Page。在TCmalloc中，基本上都是通过操作Span来管理Page，而不是直接对Page进行操作的。
Span一般存储在链表中（大对象则存在set中），因此是一个链表节点的结构：
```
    struct Span
    {
        PageID start;\\ 第一个Page的PageID
        Length length;\\ Page的数量
        Span *next; \\下一个Span的地址
        Span *prev; \\上一个Span的地址
        void *free_objects; \\小对象分配时用到的空闲单链表

        uint64_t ref_count; \\ 小对象分配时该Span被分配的小对象数量
        uint64_t all_count; \\ 小对象分配时该Span总共拥有的小对象数量
        uint64_t location; \\ Span的状态（IN_USE：被分配，IN_NORMAL：空闲，IN_RETURNED：被释放）
        uint32_t sizeclass; \\ 小对象分配时小对象的sizeclass
    };
```
从上面的代码可以看到Span有三种状态：
- IN_USE：空间被分配或者在Central Freelist中
- IN_NORMAL：空闲Span但没有被标记MADV_FREE
- IN_RETURNED： 空间Span但已经被标记MADV_FREE（如果内存紧缺，内核会优先Swap掉这部分空间。可以看[这里](https://blog.csdn.net/weixin_36145588/article/details/79656471)的解释）

具体Span的分配和回收以及这三种状态如何转换请看PageHeap

