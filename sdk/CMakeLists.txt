#/*
# *  RPLIDAR SDK
# *
# *  Copyright (c) 2009 - 2014 RoboPeak Team
# *  http://www.robopeak.com
# *  Copyright (c) 2014 - 2019 Shanghai Slamtec Co., Ltd.
# *  http://www.slamtec.com
# *
# */
#/*
# * Redistribution and use in source and binary forms, with or without
# * modification, are permitted provided that the following conditions are met:
# *
# * 1. Redistributions of source code must retain the above copyright notice,
# *    this list of conditions and the following disclaimer.
# *
# * 2. Redistributions in binary form must reproduce the above copyright notice,
# *    this list of conditions and the following disclaimer in the documentation
# *    and/or other materials provided with the distribution.
# *
# * THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
# * AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO,
# * THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR
# * PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR
# * CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL,
# * EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
# * PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS;
# * OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
# * WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR
# * OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE,
# * EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
# *
# */



# Sources mirroring sdk/Makefile (BUILD_TARGET_PLATFORM=Linux / Darwin) plus the
# win32 sources used by the Visual Studio workspaces.
set(RPLIDAR_SDK_SOURCES
    src/sl_lidar_driver.cpp
    src/hal/thread.cpp
    src/sl_crc.cpp
    src/sl_serial_channel.cpp
    src/sl_lidarprotocol_codec.cpp
    src/sl_async_transceiver.cpp
    src/sl_tcp_channel.cpp
    src/sl_udp_channel.cpp
    src/dataunpacker/dataunpacker.cpp
    src/dataunpacker/unpacker/handler_capsules.cpp
    src/dataunpacker/unpacker/handler_hqnode.cpp
    src/dataunpacker/unpacker/handler_normalnode.cpp)

if(APPLE)
    # BUILD_TARGET_PLATFORM=Darwin
    list(APPEND RPLIDAR_SDK_SOURCES
        src/arch/macOS/net_serial.cpp
        src/arch/macOS/net_socket.cpp
        src/arch/macOS/timer.cpp)
    set(RPLIDAR_SDK_DEFINITIONS _MACOS)
elseif(WIN32)
    # BUILD_TARGET_PLATFORM=Windows (Visual Studio workspaces / CMake)
    list(APPEND RPLIDAR_SDK_SOURCES
        src/arch/win32/net_serial.cpp
        src/arch/win32/net_socket.cpp
        src/arch/win32/timer.cpp)
    set(RPLIDAR_SDK_DEFINITIONS "")
elseif(UNIX)
    # BUILD_TARGET_PLATFORM=Linux
    list(APPEND RPLIDAR_SDK_SOURCES
        src/arch/linux/net_serial.cpp
        src/arch/linux/net_socket.cpp
        src/arch/linux/timer.cpp)
    set(RPLIDAR_SDK_DEFINITIONS "")
else()
    message(FATAL_ERROR "Unsupported platform: only Windows, Linux and macOS are supported")
endif()

add_library(sl_lidar_sdk STATIC ${RPLIDAR_SDK_SOURCES})

target_include_directories(sl_lidar_sdk
    PUBLIC
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
        $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}>
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/src/dataunpacker
        ${CMAKE_CURRENT_SOURCE_DIR}/src/dataunpacker/unpacker)

if(RPLIDAR_SDK_DEFINITIONS)
    target_compile_definitions(sl_lidar_sdk PRIVATE ${RPLIDAR_SDK_DEFINITIONS})
endif()

# Link dependencies mirroring mak_def.inc / sdk/Makefile:
#   - Linux: -lrt (via LD_LIBS), pthreads for the SDK internals.
find_package(Threads REQUIRED)
target_link_libraries(sl_lidar_sdk PUBLIC Threads::Threads)
if(UNIX AND NOT APPLE)
    target_link_libraries(sl_lidar_sdk PUBLIC rt)
endif()
if(WIN32)
    # ws2_32 (sockets) and winmm (timer) are also pulled in via #pragma comment(lib, ...)
    # inside the sources; linking explicitly keeps MinGW/MSVC builds consistent.
    target_link_libraries(sl_lidar_sdk PUBLIC ws2_32 winmm)
endif()

include(CMakePackageConfigHelpers)
configure_package_config_file(
  RPLiDARSDKConfig.cmake.in
  "${CMAKE_CURRENT_BINARY_DIR}/cmake/RPLiDARSDKConfig.cmake"
  INSTALL_DESTINATION lib/cmake/rplidar_sdk
)


write_basic_package_version_file(
  "${CMAKE_CURRENT_BINARY_DIR}/cmake/RPLiDARSDKConfigVersion.cmake"
  VERSION ${PROJECT_VERSION}
  COMPATIBILITY AnyNewerVersion
)

set(ConfigPackageLocation lib/cmake/rplidar_sdk)


install(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR} COMPONENT RPLiDARSDK)


install(EXPORT RPLiDARSDK
    FILE RPLiDARSDKTargets.cmake
    NAMESPACE RPLiDARSDK::
    DESTINATION lib/cmake/rplidar_sdk
    COMPONENT RPLiDARSDK
)

install(FILES
        "${CMAKE_CURRENT_BINARY_DIR}/cmake/RPLiDARSDKConfig.cmake"
        "${CMAKE_CURRENT_BINARY_DIR}/cmake/RPLiDARSDKConfigVersion.cmake"
    DESTINATION ${ConfigPackageLocation}
    COMPONENT RPLiDARSDK
)
install(TARGETS sl_lidar_sdk EXPORT RPLiDARSDK
        COMPONENT RPLiDARSDK
        RUNTIME DESTINATION bin
        LIBRARY DESTINATION lib
        ARCHIVE DESTINATION lib
        INCLUDES DESTINATION include
)

# Output name and location mirroring mak_def.inc: output/<Platform>/<Config>/libsl_lidar_sdk.a
#set_target_properties(sl_lidar_sdk PROPERTIES
#    OUTPUT_NAME sl_lidar_sdk
#    ARCHIVE_OUTPUT_DIRECTORY "${RPLIDAR_OUTPUT_ROOT}/$<CONFIG>")
#
