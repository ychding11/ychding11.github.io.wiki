### physical addresses in Kerenl
- The kernel normally uses virtual addresses.  
  - Any address returned by kmalloc(), vmalloc(), and similar interfaces is a virtual address.
  - stored in a ``void *``.
- **physical addresses** are stored as "phys_addr_t" or "resource_size_t".  
- The kernel manages device resources like registers as **physical addresses**.  
  - These are the addresses in /proc/iomem.  
- The **physical address** is not directly useful to a driver;
- It must use ioremap() to map the space and produce a virtual address.

# kernel memory with the DMA mapping facilities





## Reference
- [DMA-API-HOWTO](https://www.mjmwired.net/kernel/Documentation/DMA-API-HOWTO.txt)
- [x86-paging](http://www.cirosantilli.com/x86-paging/)