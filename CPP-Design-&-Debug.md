### NULL Pointer Crash with TBB involved
- call stack   
`tbb::internal::machine_load_store<__int64,8>::load_with_acquire(const volatile __int64 & location)`   
`tbb::internal::__TBB_load_with_acquire<__int64>(const volatile __int64 & location)`   
`tbb::internal::atomic_impl<ATextureFunction * __ptr64>::operator ATextureFunction * __ptr64()`   
`Atomic<ATextureFunction * __ptr64>::operator ATextureFunction * __ptr64()`  
`AutoPtr<ATextureFunction,Atomic<ATextureFunction * __ptr64> >::operator ATextureFunction * __ptr64()`   
`ProceduralTextureData::TextureFunction()`   
`BuildProceduralTexture(AVirtualDevice & device, const ProceduralTextureData & textureData, mat4<float> & textureMtx)`    

  - How C++ member function are called ?
  - How smartpointer convert to raw pointer ?
  - How about call `BuildProceduralTexture(device, *0, textureMtx)` ?
    - Would this be dereferenced at parameter evaluation ?
  - [TBBtutorial.pdf](https://www.inf.ed.ac.uk/teaching/courses/ppls/TBBtutorial.pdf)

## Questions
- How to debug inline function in VS ? 

## C++ Resources
- [C++ FAQ](https://isocpp.org/faq)