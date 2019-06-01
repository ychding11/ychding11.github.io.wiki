- > This Specification defines four types of functionality that queues may support: graphics, compute, transfer, and sparse memory management.    
  - different from D3D12 and Metal

- >  Command buffers submitted to a single queue respect submission order. Synchronization between the device and host, and between different queues is the responsibility of the application.

- > Explicit ordering constraints between queues can be expressed with **semaphores and fences**. Waiting on a signaled semaphore or fence guarantees that **previous writes that are available are also visible** to subsequent commands. 

- > In general, **action commands** are those commands that alter framebuffer attachments, read/write buffer or image memory, or write to query pools. **Synchronization commands** introduce explicit execution and memory dependencies between two sets of action commands
  - draw, dispatch, clear, copy, query/timestamp operations are action. It can apply to D3D12 and Metal

