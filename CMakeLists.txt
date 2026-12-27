cmake_minimum_required(VERSION 3.10)
project(cpuidtopology LANGUAGES C)

add_executable(cpuidtopology
    cpuid_topology.c
    cpuid_topology_file.c
    cpuid_topology_display.c
    cpuid_topology_parsecachetlb.c
    cpuid_topology_parsecpu.c
    cpuid_topology_tools.c
)

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    target_sources(cpuidtopology PRIVATE linux_os_util.c)
elseif(WIN32)
    target_sources(cpuidtopology PRIVATE win_os_util.c)
else()
    message(FATAL_ERROR "The sample supports Linux and Windows only")
endif()

include(CTest)
if(BUILD_TESTING)
    add_test(NAME help COMMAND cpuidtopology)
    set_tests_properties(help PROPERTIES PASS_REGULAR_EXPRESSION "Processor Topology Example")
endif()
