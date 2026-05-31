cmake_minimum_required(VERSION 3.31)
project(RTT VERSION 8.56a LANGUAGES C)

add_library(${CMAKE_PROJECT_NAME}
  RTT/SEGGER_RTT.c
  SEGGER_RTT_ASM_ARMv7M.S
  SEGGER_RTT_printf.c)

target_include_directories(${CMAKE_PROJECT_NAME} PUBLIC
  ${CMAKE_SOURCE_DIR}/config)
