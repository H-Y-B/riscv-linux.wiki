ref link:

[node & zone](https://blog.csdn.net/farmwang/article/details/66975372)

[启动期间的内存管理之bootmem_init初始化内存管理--Linux内存管理(十二)](https://blog.csdn.net/gatieme/article/details/52403924)

[内核早期内存分配器 - memblock与bootmem](https://blog.csdn.net/modianwutong/article/details/53162142) important !

----

> 0x40000000  =1GB
>
> 0x80000000  =2GB
>
> 0xc0000000  =4GB

----

PAGE_OFFSET是内核虚拟地址空间的起始地址，

PHYS_OFFSET是RAM在物理空间的起始地址，

内核空间的地址映射通常具有固定的偏移量，即： \#define __virt_to_phys(x)   (((phys_addr_t)(x) - PAGE_OFFSET + PHYS_OFFSET))



*PFN*(Page Frame number)

-----

Copy On Write,写时复制

----

empty_zero_page

----

Linux的用户态内存页大致分**两种使用情况**:

- 其中一大部分叫做**文件后备页(file-backed page)**, 顾名思义, 这种内存页的内容关联着后备存储系统中的文件, 比如程序的代码, 比如普通的文本文件, 这种内存页使用时一般通过上述的`mmap`系统调用映射到地址空间中, 并且, 在内存紧张时, 可以简单地丢弃, 因为可以从后备文件中轻易的恢复。
- 一种叫**匿名页(anonymous page)**, 这是一种普通的内存页, 比如栈或堆内存就属于这种, 这种内存页没有后备文件, 这也是其称为**匿名**的缘故

[ Linux中匿名页的反向映射](https://www.dazhuanlan.com/2019/11/14/5dcd1e7420eb8/?__cf_chl_jschl_tk__=0aefb9e1da0873122a91c08e603da73bc881a913-1601304759-0-Ad5C4FdU3_dfZ1AdSWQNinV2tgnWg1J1IpYA1HpeDCEkivJ1mn-By1TdiM_lx8C4dG9tKMkkS1guo_Tcmigvz8XzKH7Y0gM9MhW0CxnL5ip6EVhCGUxtaUq2UKuvoHq4go-RekxwvboulaHs8DLq7fnBZtdPkhP9ec8DBuDk4h-JWOzR45vRtXEF7sm3hnxO23yqz9fiBtD--S216m_xdDgB1KkHa6MmUSRgJMhPLoCaGQzDPQBnNAej5NUQ-0_pCvC8qSHLAHfM7aLibOpcnNJ0XObh4xb8o1D4xVoacHEnBOtitBMCJHxyPH93D5ucRA)    important !

[Linux内核虚拟内存管理之匿名映射缺页异常分析](https://www.cnblogs.com/linhaostudy/p/13647189.html)

----

### memblock

* reserved

  内存中的某些部分是永久的分配给内核的，比如内核代码段和数据段，ramdisk和fdt占用的空间等，它们是系统内存的一部分，但是不能被侵占，也不参与内存分配，称之为静态内存；

  GPU，Camera等都需要预留大量连续内存，这部分内存平时不用，但是系统必须提前预留好，称之为预留内存

* memory

  内存的其余部分称之为动态内存，是需要内核管理的宝贵资源



### Zones

* ZONE_DMA
* ZONE_NORMAL
* ZONE_HIGHMEM

### Node

均匀存储器存取（Uniform-Memory-Access，简称UMA）模型

非均匀存储器存取（Nonuniform-Memory-Access，简称NUMA）模型



```c
#if defined(CONFIG_HIGHMEM) && !defined(WANT_PAGE_VIRTUAL)
#define HASHED_PAGE_VIRTUAL
#endif
/*
CONFIG_HIGHMEM        是否支持高端内存
WANT_PAGE_VIRTUAL
HASHED_PAGE_VIRTUAL
*/
```

----

### 内存分配器



The SLOB Allocator (**Simple List Of Blocks 简单块列表**) 

The SLAB Allocator

The SLUB Allocator

[Linux内核：kmalloc()和SLOB、SLAB、SLUB内存分配器](https://rtoax.blog.csdn.net/article/details/108663549)

[图解slub](http://www.wowotech.net/memory_management/426.html)

