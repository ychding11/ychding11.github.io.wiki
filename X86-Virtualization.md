- "vmx" stands for Virtual Machine Extensions, which adds ten new instructions: **VMPTRLD, VMPTRST, VMCLEAR, VMREAD, VMWRITE, VMCALL, VMLAUNCH, VMRESUME, VMXOFF, and VMXON**.
- The CPU flag for VT-x capability is "vmx".

### [IOMMU](https://en.wikipedia.org/wiki/Input%E2%80%93output_memory_management_unit)
- An **input/output memory management unit (IOMMU)** allows guest virtual machines to directly use peripheral devices, such as **Ethernet, accelerated graphics cards, and hard-drive controllers**, through DMA and interrupt remapping.
- An IOMMU also allows operating systems to eliminate bounce buffers needed to allow themselves to communicate with peripheral devices.
- an IOMMU also allows operating systems and hypervisors to prevent buggy or malicious hardware.
- What is device-visible virtual address? each device has its own virtual address?
- the guest OS tried to instruct **the hardware** to perform a **direct memory access (DMA)** using **guest-physical addresses**, it would likely **corrupt the memory**.
  > - as the hardware does not know about the mapping between **the guest-physical** and **host-physical** addresses for the given virtual machine. 
  > - The corruption is avoided because **the hypervisor or host OS** intervenes in the I/O operation to apply the translations, incurring a **delay in the I/O operation**.
  - An IOMMU can solve this problem by re-mapping the addresses accessed by the hardware according to the same (or a compatible) translation table that is used to map **guest-physical address** to **host-physical addresses**.

### [APIC](https://en.wikipedia.org/wiki/Advanced_Programmable_Interrupt_Controller)
- Intel's Advanced Programmable Interrupt Controller (APIC) is a family of interrupt controllers. more advanced than Intel's 8259.
- It is one of several architectural designs intended to solve **interrupt routing efficiency** issues in **multiprocessor** computer systems.
- The APIC is a **split** architecture design, with a **local component** (LAPIC) usually integrated into the processor itself, and an optional **I/O APIC** on a system bus.
  - There is one LAPIC in each CPU in the system.
  - There is typically one I/O APIC for each peripheral bus in the system.
  - In original system designs, LAPICs and I/O APICs were connected by a dedicated APIC bus.
  - Newer systems use the system bus for communication between all APIC components.
- Local APICs (LAPICs) manage **all external interrupts** for some **specific processor** in an SMP system. In addition, they are able to accept and generate **inter-processor interrupts** (IPIs) between LAPICs.
- Another advantage of the **local APIC** is that it also provides a high-resolution (on the order of one microsecond or better) timer.
  - the APIC timer is used for example by Windows 7 when profiling is enabled, and by Windows 8 in all circumstances. 
  - Before Windows 8 claimed exclusive rights to this timer, it was also used by some programs like CPU-Z.
  - Under Microsoft Windows the APIC timer is **not** a shareable resource.
  - The **aperiodic interrupts** offered by the APIC timer are used by the Linux kernel from 2.6.18 onwards to implement its tickless kernel feature.
- I/O APICs contain a redirection table, which is used to **route** the interrupts it receives from peripheral buses to one or more local APICs.
- Use of MSI **obviates** the need for an I/O APIC.

- Also in 2012, Intel announced a similar technology for interrupt and APIC virtualization. In 2012, AMD announced their Advanced Virtual Interrupt Controller (AVIC).
- 

- [vm migration](http://www.sersc.org/journals/IJGDC/vol8_no5/33.pdf)