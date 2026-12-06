#/*
# * Copyright (C) 2014  RoboPeak
# * Copyright (C) 2014 - 2019 Shanghai Slamtec Co., Ltd.
# *
# * This program is free software: you can redistribute it and/or modify
# * it under the terms of the GNU General Public License as published by
# * the Free Software Foundation, either version 3 of the License, or
# * (at your option) any later version.
# *
# * This program is distributed in the hope that it will be useful,
# * but WITHOUT ANY WARRANTY; without even the implied warranty of
# * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# * GNU General Public License for more details.
# *
# * You should have received a copy of the GNU General Public License
# * along with this program.  If not, see <http://www.gnu.org/licenses/>.
# *
# */

# Demo applications mirroring app/Makefile (MAKE_TARGETS).
set(RPLIDAR_DEMOS simple_grabber ultra_simple custom_baudrate)

foreach(demo ${RPLIDAR_DEMOS})
    add_executable(${demo} ${demo}/main.cpp)

    target_link_libraries(${demo} PRIVATE sl_lidar_sdk)

    # Output location mirroring mak_def.inc: output/<Platform>/<Config>/<demo>
    #set_target_properties(${demo} PROPERTIES
    #        RUNTIME_OUTPUT_DIRECTORY "${RPLIDAR_OUTPUT_ROOT}/$<CONFIG>")
endforeach()

# Install rules (used by CPack packaging).
install(TARGETS ${RPLIDAR_DEMOS}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR})
