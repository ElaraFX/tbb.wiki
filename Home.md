## How to build TBB on Windows

- Open CMake to generate MSVC solution
- In CMAKE_CXX_FLAGS_RELEASE and CMAKE_C_FLAGS_RELEASE, replace all /MD with /MT
- In CMAKE_CXX_FLAGS_DEBUG and CMAKE_C_FLAGS_DEBUG, replace all /MDd with /MTd

Name|Value
---|---
TBB_BUILD_SHARED|OFF
TBB_BUILD_STATIC|ON
TBB_BUILD_TBBMALLOC|ON
TBB_BUILD_TBBMALLOC_PROXY|ON
