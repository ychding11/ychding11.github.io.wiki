## memory barrier 
- relationship between **memory barrier instruction** and **branch instruction**  ?
- [Introduction to barrier algorithms](https://6xq.net/barrier-intro/)

## Concepts of  Virtualization
- In order to increase the effective hardware resource utilization without requiring hardware modifications.
  - multiple SI(System Image) can be executed. 
  - Software termed a Virtualization Intermediary (VI) is interposed between the hardware and the SI. 
- The actual hardware resources available to each SI can vary based on workload or customer-specific policies. 

### Issue in Virtualization
- I/O intensive workloads can suffer significant performance degradation.
  - Each I/O operation must be intercepted and processed by the VI adding significant platform resource overhead. 
### SR-IOV Target
- To reduce platform resource overhead, PCI-SIG® developed the SR-IOV technology.
- The benefits of SR-IOV technology are:        
  - The ability to eliminate VI involvement in main data movement actions(DMA, Memory space access, interrupt processing). 
  - Elimination of VI interception and processing of each I/O operation can provide significant application and platform performance improvements. 
  - Standardized method to control SR-IOV resource configuration and management through Single Root PCI Manager
  - The ability to **integrate** SR-IOV with other I/O virtualization technologies such as Address Translation Services (ATS), Address Translation and Protection Table (ATPT) technologies, and interrupt remapping technologies to create a robust, complete I/O virtualization solutions. 

### NVIDIA vGPU
- NVIDIA vGPU cannot currently be used in any meaningful way with IOMMU because
  - the GPU hardware only supports a single PCIe routing ID.
- Implementing SR-IOV allows the GPU to support multiple Routing IDs, each associated with a virtual function on the GPU. 
  - DMA requests targeting different VM memory spaces are tagged with different Routing IDs which have a 1:1 correspondence with each VM
  - therefore can be handled as separate translation domains by the IOMMU.     
- Beyond the primary security benefit of implementing SR-IOV
  - the technology also provides a standardized mechanism for hypervisors to enumerate and present PCIe functions for direct use by Virtual Machines. 
- In the current NVIDIA vGPU implementation, this is achieved by bespoke software mechanisms that are specific to NVIDIA and the hypervisor. 
- Using SR-IOV provides an opportunity to simplify the implementation and will assist in having vGPU adopted in Microsoft's Hyper-V implementation. Hyper-V supports SR-IOV devices today but does not support vGPU. 
- PCIe Multi-Function Device

  > - PCI enumeration process acquires a Bus No.
  > - Alternative Routing Identifier (ARI) can support up to 256 Function.
  > - Each PCIe Function has a set of unique physical resources including a separate configuration space and BAR.  
  > - Each PCIe Function can be assigned to each SI.
- GPU Convention for PCIe BAR.
  > - BAR0 - registers    
  > - BAR1 - Frame buffer memory for RM clients   
  > - BAR2 - RM managed (instance) memory   
  > - BAR3 - VBIOS IOBAR   

- The "System Page Size" field defines the page size used to map the VF’s PCIe memory addresses. PF’s IOV Capabilities must be enabled. 
- The value chosen for the "System Page Size" must be one of the "Supported PageSizes" in the SR-IOV extended capability.
- The behavior of VF BARs is the same as the normal PCI Memory Space BARs, except that a VF BAR describes the aperture for each VF, whereas a PCI BAR describes the aperture for a single Function.
---
- A Conventional Reset to a Device shall cause all Functions(both PFs and VFs) to be reset to their original, power-on state. Conventional Reset clears VF Enable in the PF. Thus, VFs no longer exist after a Conventional Reset. 
- VFs must support Function Level Reset (FLR). Software may use FLR to reset a VF. FLR to a VF affects a VF’s state but does not affect its existence in PCI Configuration Space or PCI Bus address space. The VFs BARn and MSE in the PF’s SR-IOV extended capability are unaffected by FLRs issued to the VF.
- PFs must support FLR. FLR to a PF resets the PF state as well as the SR-IOV extended capability including VF Enable
which means that VFs no longer exist. 

- VF MSE(Memory Space Enable) and VF Enable
- PCI Express Type 0 Configuration Space Header
- PCI Express Capability Structure,PFs and VFs are required to implement this capability
- Single Root I/O Virtualization Extended Capabilities,VF BAR0, VF BAR1, … VF BAR5(3.3.14)
- Table 3-21 SR-IOV Usage of PCI Standard Capabilities 
- Table 3-22 SR-IOV Usage of PCI Express Extended Capabilities  

---
- difference between Hub MMU and GPC MMU? 

### PCIe
- [Writing a Linux PCI Device Driver with a QEMU Virtual Device](http://nairobi-embedded.org/linux_pci_device_driver.html)

### Spec 
- [SINGLE ROOT I/O VIRTUALIZATION AND SHARING SPECIFICATION, REV. 1](http://composter.com.ua/documents/sr-iov1_1_20Jan10_cb.pdf)
- [Address Translation Services Revision 1.1](http://composter.com.ua/documents/ats_r1.1_26Jan09.pdf)
- [IOMMU Spec](https://support.amd.com/TechDocs/48882_IOMMU.pdf)
- [HBM@youtube](https://www.youtube.com/results?search_query=HBM+dram&pbjreload=10)

## Course & Programming Guide
- [Cache Structure](http://www.csbio.unc.edu/mcmillan/Media/L20Spring2013.pdf)
- [cis565-fall-2014@University of Pennsylvania](http://cis565-fall-2014.github.io/index.html)
- [Parallel Computer Architecture and Programming@CMU](http://15418.courses.cs.cmu.edu/spring2016/home)
- [CUDA C Programming Guide@Nvidia](http://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf)
- [MPI Introduce](http://mpitutorial.com/tutorials/mpi-introduction/)