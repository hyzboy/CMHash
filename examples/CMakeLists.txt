# CMHash Examples
#
# 刻意不使用 cm_example_project_base：那个宏会强制链接 CMCore/CMUtil，
# 而 CMHash 的边界就是「只依赖 CMCoreType」。示例要能证明这一点。

# 目标名带模块前缀:聚合构建时所有 CM 模块的 examples/ 共享同一个 target 命名空间,
# 裸名 WyHashTest 会与 CMCoreType/examples 里同名示例冲突(configure 直接失败)。
set(WYHASH_EXAMPLE_TARGET CMHashWyHashTest)

add_executable(${WYHASH_EXAMPLE_TARGET} WyHashTest.cpp)

target_link_libraries(${WYHASH_EXAMPLE_TARGET} PRIVATE CMCoreType)
target_include_directories(${WYHASH_EXAMPLE_TARGET} PRIVATE ${CMHASH_ROOT_INCLUDE_PATH})

set_target_properties(${WYHASH_EXAMPLE_TARGET} PROPERTIES
    CXX_STANDARD 20
    CXX_STANDARD_REQUIRED ON
    FOLDER "Examples/CMHash")

if(WIN32 AND DEFINED HGL_MATH_LIB)
    target_link_libraries(${WYHASH_EXAMPLE_TARGET} PRIVATE ${HGL_MATH_LIB})
    set_debugger_directory(${WYHASH_EXAMPLE_TARGET} ${CMAKE_CURRENT_SOURCE_DIR})
endif()
