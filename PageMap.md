PageMap存储这PageID到Span的映射关系。Page实际上都是通过Span来管理的，但在释放空间的时候，实际上就只知道PageID，这时候就需要通过PageMap来得到对应的Span。

### 结构
PageMap实际上是一个索引数组，只是这个数组大了，需要分层，并且按需分配。64位系统这里采用了三层结构：
[![W9dzlT.png](https://z3.ax1x.com/2021/07/11/W9dzlT.png)](https://imgtu.com/i/W9dzlT)
若Page的大小位为8kb，那么PageID就是51位，可以分为三个17位，前17位从第一层索引数组得到第二层的索引数组，中17位则从第二层的索引数组得到第三层的索引数组，最后17位则从第三层索引数组得到Span的地址。
### 按需分配
初始化PageMap时，系统就通过PageHeapAllocator分配第一层索引数组，而其余的索引数组就只有用到的时候才会分配。因此到从PageMap中写入映射关系时，都会检查对应的索引数组是否被分配，如果没有就是用PageHeapAllocator分配。

