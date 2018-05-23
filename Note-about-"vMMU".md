- Inside the MMU will be a new BAR0 hypervisor-accessible table which will contain information about which VM has access to which segments of FB memory. These can be allocated on 256M granularity, and assuming a 64GB max addressable memory, the table would contain a 256-bit entry by 64 rows.

- Key PCI attributes, such as its usage model, load-store architecture, and software interfaces, are maintained, whereas its parallel bus implementation is 5 replaced by a highly scalable, fully serial interface.
- point-to-point interconnects, Switch-based technology, and packetized protocol to deliver new levels of performance and features. Power Management, Quality Of Service (QoS), Hot-Plug/Hot-Swap support, Data Integrity, and Error Handling.

- A fabric is composed of point-to-point Links that interconnect a set of components.
  - A Root Complex (RC) denotes the root of an I/O hierarchy that connects the CPU/memory subsystem to the I/O.
  - Endpoint refers to a type of Function that can be the Requester or Completer of a PCI Express transaction either on its own behalf or on behalf of a distinct non-PCI Express device.

- A Legacy Endpoint must be a Function with a Type 00h Configuration Space header.
  - A PCI Express Endpoint must be a Function with a Type 00h Configuration Space header.