- > This Specification defines four types of functionality that queues may support: graphics, compute, transfer, and sparse memory management.    
  - different from D3D12 and Metal

- >  Command buffers submitted to a single queue respect submission order. Synchronization between the device and host, and between different queues is the responsibility of the application.

- > Explicit ordering constraints between queues can be expressed with **semaphores and fences**. Waiting on a signaled semaphore or fence guarantees that **previous writes that are available are also visible** to subsequent commands. 

- > In general, **action commands** are those commands that alter framebuffer attachments, read/write buffer or image memory, or write to query pools. **Synchronization commands** introduce explicit execution and memory dependencies between two sets of action commands
  - draw, dispatch, clear, copy, query/timestamp operations are action. It can apply to D3D12 and Metal

- > The devices, queues, and other entities in Vulkan are represented by Vulkan objects. At the API level, all objects are referred to by handles. There are two classes of handles, dispatchable and non-dispatchable. Dispatchable handle types are a pointer to an opaque type. Non-dispatchable handle types are a 64-bit integer type whose meaning is implementation-dependent, and may encode object information directly in the handle rather than acting as a reference to an underlying object.
- > All objects created or allocated from a VkDevice (i.e. with a VkDevice as the first parameter) are private to that device, and must not be used on other devices.
- > While object creation and destruction are generally expected to be low-frequency occurrences during runtime, allocating and freeing objects can occur at high frequency.

---

- Buffer(Resource) usage is specified when creation. For example **VK_BUFFER_USAGE_TRANSFER_SRC_BIT** (specify resource can be used as a copy source)  
- Buffer sharing mode is specified when creation in case the buffer would be used in multiple command queue.
- Vulkan use **VkMemoryRequirements structure** to represent the memory info (size, alignment, flag bits) of the resource object.
- Buffer object and Device memory object are separated explicitly. So that they can be bound flexisibly.
- **vkCmdUpdateBuffer()**  use copy engine to update  uniform buffer. The normal way is **"map-update-unmap"** mode.
- Buffer view is used to interpret the buffer data to shader in a certain format. Not all buffer can have a buffer view.

- Vulkan requires an **"command buffer pool"** from which **command buffer** created. It would reuse created command buffer. So an explicit pool is in use.
- Resource creation has a certain pattern: VkXXXXCreateInfo object encodes info required and transfer as parameter into resource creation API such as **vkCreateCommandPool()** .
- Vulkan replaces Texture with Image. Each image subresource has its own Image Layout. Image Layout is a performance hint to Hardware. It matches with Hardware's access type. For example, depth read/write access, copy source, copy destination, color read/write access(VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL). When an image subresource has multiple purposes, it needs to transition between different Image Layout. Image Layout is a concept which is not in DX12 or Metal.
- Compared with metal, there is No "Command Encoder". Pipeline state object shall bind to "Command Buffer" explicitly.
- vkCmdBeginRenderPass() instance a "Render Pass". It seem like it assembles begin a "Render Encoder".

