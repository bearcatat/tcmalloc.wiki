# TCMalloc
TCMalloc是谷歌开发的内存管理算法，它可以对抗内存碎片，在多线程场景中快速分配内存，要比内置的malloc分配小对象时快。
其他模块请看：
**[PageHeap](https://github.com/bearcatat/tcmalloc/wiki/PageHeap)**
**[CentralFreeList](https://github.com/bearcatat/tcmalloc/wiki/CentralFreeList)**
**[ThreadCache](https://github.com/bearcatat/tcmalloc/wiki/ThreadCache)**
# Page
TCMalloc将虚拟内存分成一页页（Page）来管理，向系统申请和释放内存时都是用Page为单位。这里用的是每8kb为一页。每个Page都会有自己的PageId，一般是通过Page头地址右移13位得到。