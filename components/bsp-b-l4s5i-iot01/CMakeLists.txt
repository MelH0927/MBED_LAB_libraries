file(GLOB_RECURSE SRC "Drivers/*.c")

add_library(bsp-b-l4s5i-iot01 ${SRC})

target_include_directories(bsp-b-l4s5i-iot01 PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/Drivers/BSP/B-L475E-IOT01
    ${CMAKE_CURRENT_SOURCE_DIR}/Drivers/BSP/Components
)

target_link_libraries(bsp-b-l4s5i-iot01 mbed-os)