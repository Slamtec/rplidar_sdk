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

cmake_minimum_required(VERSION 3.12)

project(rplidar_sdk
    VERSION 2.1.0
    DESCRIPTION "Slamtec RPLIDAR Public SDK for C++"
    LANGUAGES CXX)

option(RPLIDAR_BUILD_SDK "Build the sl_lidar_sdk static library" ON)
option(RPLIDAR_BUILD_APPS "Build demo applications" ON)

# Default to Release, mirroring `make` (use -DCMAKE_BUILD_TYPE=Debug for a debug build).
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

# C++11, mirroring mak_def.inc (-std=c++11).
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Common tuning flags from mak_def.inc (CTUNING / CWARN): -funsigned-char, -fPIC, -Wall.
# GCC/Clang-only; MSVC uses its own warning flags instead.
if(MSVC)
    add_compile_options(/W4)
else()
    add_compile_options(-funsigned-char -fPIC -Wall)
endif()

# Output layout mirroring mak_def.inc: output/<Platform>/<Config>/
set(RPLIDAR_OUTPUT_ROOT "${CMAKE_SOURCE_DIR}/output/${CMAKE_SYSTEM_NAME}")

include(GNUInstallDirs)

install(FILES ${CMAKE_CURRENT_SOURCE_DIR}/LICENSE
    DESTINATION ${CMAKE_INSTALL_DATADIR}/doc/rplidar-sdk)

add_subdirectory(sdk)

if(RPLIDAR_BUILD_APPS)
    if(NOT RPLIDAR_BUILD_SDK)
        message(FATAL_ERROR "Demo applications require the SDK to be built (RPLIDAR_BUILD_SDK=ON)")
    endif()
    add_subdirectory(app)
endif()

# ---------------------------------------------------------------------------
# Packaging (CPack)
#   Linux   -> DEB package
#   Windows -> NSIS installer
#   macOS   -> DMG disk image
# Build with: cmake --build <build-dir> --target package  (or run `cpack`)
# ---------------------------------------------------------------------------
set(CPACK_PACKAGE_NAME "rplidar-sdk")
set(CPACK_PACKAGE_VERSION "${PROJECT_VERSION}")
set(CPACK_PACKAGE_VENDOR "Slamtec")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Slamtec RPLIDAR Public SDK for C++")
set(CPACK_PACKAGE_DESCRIPTION "Slamtec RPLIDAR Public SDK for C++. Provides the sl_lidar_sdk static library and demo applications (simple_grabber, ultra_simple, custom_baudrate) for Linux, macOS and Windows.")
set(CPACK_PACKAGE_CONTACT "support@slamtec.com")
set(CPACK_PACKAGE_HOMEPAGE_URL "https://www.slamtec.com")
set(CPACK_RESOURCE_FILE_LICENSE "${CMAKE_CURRENT_SOURCE_DIR}/LICENSE")

if(WIN32)
    set(CPACK_GENERATOR "NSIS")
    set(CPACK_NSIS_PACKAGE_NAME "RPLIDAR SDK")
    set(CPACK_NSIS_DISPLAY_NAME "RPLIDAR SDK ${PROJECT_VERSION}")
    set(CPACK_NSIS_CONTACT "support@slamtec.com")
    set(CPACK_NSIS_URL_INFO_ABOUT "https://www.slamtec.com")
    set(CPACK_NSIS_ENABLE_UNINSTALL_BEFORE_INSTALL ON)
elseif(APPLE)
    set(CPACK_GENERATOR "DragNDrop")
    set(CPACK_DMG_VOLUME_NAME "RPLIDAR SDK")
    set(CPACK_DMG_FORMAT "UDZO")
else()
    set(CPACK_GENERATOR "DEB")
    set(CPACK_DEBIAN_PACKAGE_MAINTAINER "Slamtec <support@slamtec.com>")
    set(CPACK_DEBIAN_PACKAGE_SECTION "devel")
    set(CPACK_DEBIAN_PACKAGE_PRIORITY "optional")
    set(CPACK_DEBIAN_PACKAGE_HOMEPAGE "https://www.slamtec.com")
endif()

include(CPack)
