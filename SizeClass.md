为了加快分配速度和回收速度，TCmalloc采取了批量分配和批量回收的方式。
SizeClass实际上时TCmalloc对小对象大小的一种分类，并且规定了该SizeClass分配时所需Span数量，批量回收时的对象数量。

TCmalloc对小对象的大小分成了85类（不包括大小为0的），最小的为8B，最大的为256KB。

SizeClass在[这篇博文](https://wallenwang.com/2018/11/tcmalloc/#ftoc-heading-33)有详细介绍

