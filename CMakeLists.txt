cmake_minimum_required(VERSION 3.31)
project(RTT VERSION 8.56.0 LANGUAGES C ASM)

add_library(${PROJECT_NAME}
  RTT/SEGGER_RTT.c
  RTT/SEGGER_RTT_ASM_ARMv7M.S
  RTT/SEGGER_RTT_printf.c)

target_include_directories(${PROJECT_NAME} PUBLIC
  ${CMAKE_SOURCE_DIR}/config)
