cmake_minimum_required(VERSION 3.16)

# Set the components directory to point back to the main project
set(EXTRA_COMPONENT_DIRS "../components")
set(TEST_COMPONENTS blackbox_logger)
include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(test_blackbox_logger)
