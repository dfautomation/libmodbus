cmake_minimum_required(VERSION 3.14.4)
project(libmodbus)

find_package(ament_cmake REQUIRED)

###########
## Build ##
###########

add_library(modbus
  src/modbus-data.c
  src/modbus-rtu.c
  src/modbus-tcp.c
  src/modbus.c
)

target_include_directories(modbus PUBLIC
  "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>"
  "$<INSTALL_INTERFACE:include/${PROJECT_NAME}>"
)

#############
## Install ##
#############

## Mark executables and/or libraries for installation
install(TARGETS modbus
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
  INCLUDES DESTINATION include
)

## Mark cpp header files for installation
install(DIRECTORY src/
  DESTINATION include/${PROJECT_NAME}
  FILES_MATCHING PATTERN "*.h"
)

# ament_export_include_directories("include/${PROJECT_NAME}")
# ament_export_libraries(modbus)
ament_export_dependencies()
ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
ament_package()
