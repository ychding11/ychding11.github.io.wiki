- search keyword
  >  - Sending core2lst_bl_table:.*task_id=0x01 cta_id=0x0 block_idx=0x00
  >  - ctaId=0.*PC=.*taskID: 0x001.*SETLMEMBASE 
  >  - smv2mpc_warp_status_done:.*warpgid=0x06000013
  >  - setWarpLocalBaseCompute:.*warpID=0x20.*basePtr=0x[0-9a-f]\+
  >  - cta:(0x[0-9a-f]\\+, 0x[0-9a-f]\\+, 0x[0-9a-f]\\+)
- call stack    
` 	tbb::internal::machine_load_store<__int64,8>::load_with_acquire(const volatile __int64 & location)`
 	`tbb::internal::__TBB_load_with_acquire<__int64>(const volatile __int64 & location)`
 	`tbb::internal::atomic_impl<ATextureFunction * __ptr64>::operator ATextureFunction * __ptr64()`
 	`Atomic<ATextureFunction * __ptr64>::operator ATextureFunction * __ptr64()`
 	`AutoPtr<ATextureFunction,Atomic<ATextureFunction * __ptr64> >::operator ATextureFunction * __ptr64()`
 	`ProceduralTextureData::TextureFunction()`
 	`BuildProceduralTexture(AVirtualDevice & device, const ProceduralTextureData & textureData, mat4<float> & textureMtx)`
- [TBBtutorial.pdf](https://www.inf.ed.ac.uk/teaching/courses/ppls/TBBtutorial.pdf)
## GDB commands
- save the output of gdb commands to a file.
  > `set logging on`    
  > `show logging`    
  see [Logging-Output](https://www-zeuthen.desy.de/unix/unixguide/infohtml/gdb/Logging-Output.html).

