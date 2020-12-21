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

----

### Zones

* ZONE_DMA
* ZONE_NORMAL
* ZONE_HIGHMEM

### Node

NUMA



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





