- The IOMMU allows each I/O device in the system to be assigned to a specific domain and a distinct set of I/O page tables. 
- When an I/O device attempts to read or write system memory
  - the IOMMU intercepts the access, determines the domain to which the device has been assigned
  - uses the TLB entries associated with that domain or the I/O page tables associated with that I/O device to determine whether the access is to be permitted.

- The IOMMU reads three tables in system memory to perform permission checks, interrupt remapping, and address translations.

- The Device Table is a table indexed by DeviceIDs, and Each Device Table entry contains:
  1. mode bits
  1. a pointer to the I/O page tables
  1. a pointer to an interrupt remapping control table
  1. a set of control bits,
  1. a 16-bit DomainID. acting as an address space identifier.
     - allowing multiple devices sharing the same I/O page tables to share the same translation cache resources on the
IOMMU. The page tables must be the same for all devices that share a DomainID.
- The I/O page table(s)
  - Each Device Table entry may specify a different I/O page table, or different Device Table entries may share the same I/O page tables. 
  - Each time the IOMMU processes a device access to memory
    1. it looks up the device virtual address (DVA) in its translation cache and/or the appropriate I/O page tables to determine whether the device has permission, as well as (if permitted) the system physical address to access.
- command buffer
  - The IOMMU accepts commands queued by the processor through a circular buffer located in system memory.
- event log
  - The IOMMU reports a typical events to the processor by means of another circular buffer, the event log, located in system memory.
- guest virtual APIC tables: The IOMMU can update guest interrupt request status.
- guest virtual APIC log: The IOMMU can report guest virtual interrupts sent to a guest that is not running.
- interrupt remapping table(s):
  - Each Device Table entry may specify an interrupt remapping table. Each time the IOMMU processes a device interrupt request, it looks up the IRTE to remap the interrupt to the destination with a translated vector.
- peripheral page request log:
  - The IOMMU can accept requests from PRI-capable peripherals to service page change requests. 
  - These requests are reported in a circular buffer, the PPR log, located in system memory.