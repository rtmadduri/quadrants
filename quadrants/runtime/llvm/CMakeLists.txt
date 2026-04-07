# ./quadrants/runtime/llvm/CMakeLists.txt

add_library(llvm_runtime)
target_sources(llvm_runtime
  PRIVATE
    llvm_runtime_executor.cpp
    llvm_context.cpp
    snode_tree_buffer_manager.cpp
    kernel_launcher.cpp
  )

# When LLVM is built without RTTI (e.g. ROCm LLVM), typeinfo symbols for
# LLVM classes are missing.  This stub provides them using the Itanium ABI
# layout so quadrants code (compiled with RTTI) can inherit from LLVM types.
if (DEFINED LLVM_ENABLE_RTTI AND NOT LLVM_ENABLE_RTTI)
    message(STATUS "LLVM built without RTTI — adding llvm_rtti_stub.c")
    target_sources(llvm_runtime PRIVATE llvm_rtti_stub.c)
endif()

target_include_directories(llvm_runtime
  PRIVATE
    ${PROJECT_SOURCE_DIR}
    ${PROJECT_SOURCE_DIR}/external/eigen
    ${PROJECT_SOURCE_DIR}/external/spdlog/include
    ${LLVM_INCLUDE_DIRS}
  )

target_link_libraries(llvm_runtime PRIVATE ${llvm_libs})


if (APPLE AND "${CMAKE_SYSTEM_PROCESSOR}" STREQUAL "arm64")
    target_link_libraries(llvm_runtime PRIVATE ${llvm_aarch64_libs})
endif()

if (QD_WITH_CUDA)
    target_link_libraries(llvm_runtime PRIVATE ${llvm_ptx_libs})
endif()

if (QD_WITH_AMDGPU)
    target_link_libraries(llvm_runtime PRIVATE ${llvm_amdgpu_libs})
endif()

target_link_libraries(llvm_runtime PRIVATE ti_device_api)
