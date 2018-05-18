- Requests with address-space-identifier: 
  - These are memory requests with additional information identifying the targeted process address space from endpoint devices supporting virtual memory capabilities.
- A domain abstractly defined as: 
  1. an isolated environment in the platform,
  1. a subset of the host physical memory is allocated to.
- the domain’s assigned devices 
  1. I/O devices that are allowed to access physical memory directly
  1. allocated to a domain.
- For virtualization
  - software may treat each virtual machine as a separate domain.
- Each domain has a view of physical address space 
  - It may be different than the host physical address space.

## Map device into domain
### identify the device
- Each inbound request appearing at the address-translation hardware
  - required to identify the device originating the request.
  - it is implementation dependent.
- For PCI-Express devices, 
  - the source-id is the requester identifier in the PCI-Express transaction layer header.
### The root-table functions
- The root-table functions as the top level structure to map devices to their respective domains.
  - 4-KByte in size and contains 256 root-entries.
  - The present field indicates the root-entry is present and the context-table pointer (CTP) field is initialized.
  - The context-table pointer references the context-table for devices on the bus identified by the root-entry.

- [vt-directed-io-spec.pdf](http://composter.com.ua/documents/vt-directed-io-spec.pdf)