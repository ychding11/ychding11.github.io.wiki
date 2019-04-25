### new concept in c++ 11
- std::mutex is neither copyable nor movable. So Do NOT use it as a class member.
- [C++ Core Guidelines@github](https://github.com/isocpp/CppCoreGuidelines/blob/04537cdb111458254f321c7e7f4fcbea3736a5a2/CppCoreGuidelines.md#Rh-override)
- [pure virtual function, override, final](https://arne-mertz.de/2015/12/modern-c-features-override-and-final/)
  - override virtual or pure virtual explicitly is encouraged.
  - final prohibits override virtual function in subclass or extends parent class.
    - key word: **final override, override final** are the same.
  - It make scene that pure virtual function has its definition. 
    - common parts are shared in all subclasses.
- [@autoreleasepool](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/mmAutoreleasePools.html)
  - It is not a c++ 11 feature. It is a mix programming of C++ and Objective-C.
  - So the code should be compiled by Clang ? 
  - In which cases, auto release pool is needed ? There is an explanation in page above. 
- [inline, __inline, and __forceinline](https://msdn.microsoft.com/library/355f120c-2847-4608-ac04-8dda18ffe10c)
  - use case, pros & cons included.
- [The Token Pasting (##) Operator](https://complete-concrete-concise.com/programming/c/preprocessor-the-token-pasting-operator/)
  - How about the generated new token is invalid ? It depends on compilers.
  - Examples in page is very inspired.
### Control Optimization on Windows
```
// Only apply to single function
#pragma optimize( "", off )
#pragma optimize( "", on )
```
### How to develop new features

### How to cooperate between teams

### How to Analyze Graphic Performance issue
- It is important to do overview analysis first by analysis tools.
- It should avoid detailed analysis at first time.
### Microsoft specific attribute for C++
A variable’s **storage class** gives information about the storage location of variable in memory, default initial value, scope of the variable and it’s lifetime. Storage class specifiers supported in C++ are **auto, register, static, extern and mutable** .
- [Extended attribute grammar in Microsoft](https://docs.microsoft.com/en-us/cpp/cpp/declspec?view=vs-2019) specifying storage-class information uses the **__declspec** keyword. For Example, 
` __declspec(deprecated("** this is a deprecated function **")) void func2(int) {} `
- [C++ Standard Attribute](https://docs.microsoft.com/en-us/cpp/cpp/attributes?view=vs-2019)

### Intrinsics in VS2015
- Intrinsics allow a programmer to utilize single instruction, multiple data (SIMD) instructions to perform multiple operations in parallel.
  - [how-to-use-intrinsics in intel C++ Compiler](https://software.intel.com/en-us/articles/how-to-use-intrinsics)
- [IntrinsicsGuide@intel](https://software.intel.com/sites/landingpage/IntrinsicsGuide/#techs=SSE2&expand=1160)
- Intrinsics are assembly-coded functions.
  - Allow to use C++ function calls and variables in place of assembly instructions.
  - Intrinsics are expanded inline eliminating function call overhead. 
  - Improve code readability, assist instruction scheduling, and help reduce debugging.
  - Intrinsics give access to instructions that cannot be generated using standard constructs of the C and C++ languages.

### DX11 report "DXGI_ERROR_DEVICE_REMOVED" switching from HW Device to WARP
- Microsoft's [advice about device removed](https://docs.microsoft.com/en-us/previous-versions/windows/apps/dn458383(v=win.10)#instructions)
  - [dxgi error table](https://docs.microsoft.com/en-us/windows/desktop/direct3ddxgi/dxgi-error)
- How should app handle this event gracefully with constrains of performance ?
- Should be Graphic Library's responsibility to handle this event ?
  - Is Graphic Library capable of this ?
- Does it definitely report "device removed" when switching from HW to Warp at any circumstance?
### NULL Pointer Crash with TBB involved
- Call stack is different with ordinary NULL Pointer Crash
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
  - how to tell compiler ignore the inline hint and treat it as a regular function call ?

## C++ Resources
- [C++ FAQ](https://isocpp.org/faq)