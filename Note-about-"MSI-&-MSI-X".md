## Requirements for Linux Kernel
- Devices may support both MSI and MSI-X, but only one can be enabled at a time.
- PCI devices are initialised to use pin-based interrupts. The device driver has to set up the device to use MSI or MSI-X. 
- To support MSI or MSI-X, the kernel must be built with the CONFIG_PCI_MSI option enabled.
- An MSI is delivered via a vector that is different from the vector of a pin-based interrupt.

## Why **MSI** is better than pin-based interrupt
- Pin-based PCI interrupts are often shared amongst several devices. It leads to reduced performance. 
  > - MSIs are never shared, so this problem cannot arise.
- When a device writes data to memory, then raises a pin-based interrupt, it is possible that the interrupt may arrive before all the data has arrived in memory. So the interrupt handler must read a register on the device to confirm.
  > - Using MSIs avoids this problem as the interrupt-generating write cannot pass the data writes, so by the time the interrupt is raised, the driver knows that all the data has arrived in memory.
- PCI devices can only support a single pin-based interrupt per function. Often drivers have to query the device to find out what event has occurred, slowing down interrupt handling for the common case.  
  > - With MSIs, a device can support more interrupts, allowing each interrupt to be specialised to a different purpose.  

## MSI-X is better than MSI
- MSI-X supports any number of interrupts between 1 and 2048. 
  - MSI is restricted to a maximum of 32 interrupts (and must be a power of two).  
- MSI interrupt vectors must be allocated consecutively
  - system might not be able to allocate as many vectors for MSI as it could for MSI-X. 
- On some platforms, MSI interrupts must all be targeted at **the same set** of CPUs
  - MSI-X interrupts can all be targeted at different CPUs.

## How MSI works
- How to **request service**
  - An MSI function writes the contents of the Message Data register to the address specified by the contents of the Message Address register.
    > - A read of the address specified by the contents of the Message Address register produces undefined results.
- how to disable or defer message sending <sup>9/23,msi-x_ecn</sup>
  - The **Mask Bits and Pending Bits** registers enable software to disable or defer message sending on a **per-vector** basis

### MSI-X capability structure <sup>10/23,msi-x_ecn</sup>
- MSI capability structure directly contains all of the control/status information for the function's vectors, 
- MSI-X capability structure points to an **MSI-X Table** structure and a **MSI-X Pending Bit Array (PBA)** structure, each residing in Memory Space.
- To request service using **a given MSI-X Table entry** <sup>11/23,msi-x_ecn</sup>
  > - a function performs a DWORD memory write transaction using the contents of the Message Data field entry for data, the contents of the Message Address field for address. 
  > - A memory read transaction from the address targeted by the MSI-X message produces undefined results.

### Questions
- In a MSI write request, what's the actual meaning of "Message Address" & "Message Data"?
- What's the actual meaning of "MSI-X Table" & "MSI-X PBA Table"?

## Reference
- [msi-x_ecn SPEC](https://pcisig.com/sites/default/files/specification_documents/msi-x_ecn.pdf)
- [MSI-HOWTO.txt in Linux Kernel](https://elixir.bootlin.com/linux/v4.7/source/Documentation/PCI/MSI-HOWTO.txt)
- [Presentation of basic concepts and evolution from PCI through PCI-X® to PCI Express®](http://www.cs.uml.edu/~bill/cs520/slides_15A_PCI_Express.pdf)
- [MSI & MSI-X Implementation on sun SPARC](http://community.qnx.com/sf/sfmain/do/downloadAttachment/projects.community/discussion.community.topc21944/post93964;jsessionid=C7505E29A4E991B7F42ED649A13F90FC?id=atch11922)