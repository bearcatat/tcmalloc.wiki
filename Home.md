# TCMalloc
TCMalloc是谷歌开发的内存管理算法，它可以对抗内存碎片，在多线程场景中快速分配内存，要比内置的malloc分配小对象时快。
其他模块请看：
**[PageHeap](https://github.com/bearcatat/tcmalloc/wiki/PageHeap)**
**[CentralFreeList](https://github.com/bearcatat/tcmalloc/wiki/CentralFreeList)**
**[ThreadCache](https://github.com/bearcatat/tcmalloc/wiki/ThreadCache)**
# Page
TCMalloc将虚拟内存分成一页页（Page）来管理，向系统申请和释放内存时都是用Page为单位。这里用的是每8kb为一页。每个Page都会有自己的PageId，一般是通过Page头地址右移13位得到。
# Span
Span为n个连续的Page，TCMalloc不会直接向系统申请和释放Page，而是将几个Page作为Span批量申请。总的来说，TCMalloc在正常情况下不会申请只含一个Page的Span，而是申请包含多个Page的Span。Span是通过PageHeap来管理的，具体可以看相应的[Wiki Page](https://github.com/bearcatat/tcmalloc/wiki/PageHeap)。