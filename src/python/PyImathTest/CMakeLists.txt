# SPDX-License-Identifier: BSD-3-Clause
# Copyright Contributors to the OpenEXR Project.

#
# This test has two parts:
#   1. The PyImathTestC executable, which validates the C++ API from the
#      PyImath library
#   2. The pyImathTest.py python code that validates the behavior of
#      the wrappings
#

if("${CMAKE_PROJECT_NAME}" STREQUAL "")

  #
  # This allows the PyImathTest project to serve as an example of a
  # project using Imath as an external dependency, used in the CI workflow
  # to validate that the project exports the proper CMake config.
  #
  # Treat the test source and executable as a project relying on Imath
  # as a pre-built library.
  #
  # This section is activated when running cmake with
  # src/python/PyImathTest as the source directory (with
  # CMAKE_PREFIX_PATH set to an imath installation)
  #

  message(STATUS "Building PyImathTest as standalone project")

  cmake_minimum_required(VERSION 3.12)
  project(PyImathTest)

  find_package(Python3 REQUIRED COMPONENTS Interpreter Development)
  set(PYIMATH_PYTHON_EMBED_FOUND ${Python3_Development_FOUND})
  find_package(Boost REQUIRED COMPONENTS python)

  find_package(Imath COMPONENTS PyImath)
endif()

message (STATUS "Configuring PyImathTest")

set(PYIMATH_MODULE_NAME imath) 
set(PYIMATH_MODULE ${PYIMATH_MODULE_NAME}_module)
set(PYIMATH_LIBRARY PyImath)

set(PYIMATH_TEST_SOURCES main.cpp testStringTable.cpp)

# PyImathTestC embeds the interpreter, so it needs libpython
# (Python3::Python), which is not available everywhere, e.g. in the
# manylinux images used to build wheels. It also links the PyImath
# library directly, which is unsupported with an internal Boost.Python
# (the test program and the imath module would each get their own copy
# of Boost.Python and its type registry).

if(IMATH_USE_INTERNAL_BOOST)
  message(STATUS "Boost.Python is internal, skipping PyImathTestC (PyImath library not supported in this configuration)")
elseif(NOT PYIMATH_PYTHON_EMBED_FOUND)
  message(STATUS "Python3 Development.Embed (libpython) not found, skipping PyImathTestC")
else()

add_executable(PyImathTestC ${PYIMATH_TEST_SOURCES})

target_link_libraries(PyImathTestC 
    Imath::Imath
    Imath::PyImath
    Boost::boost
    Boost::python
    Python3::Python
)

# Test of the exported PyImath C++ API

# In the standalone project the imath module and PyImath library are
# not targets, so no tests are registered; the CI step runs the
# executable directly with PYTHONPATH and PATH set.
if(TARGET ${PYIMATH_MODULE})
  add_test(NAME PyImath.PyImathTestC COMMAND $<TARGET_FILE:PyImathTestC>)
  set_tests_properties(PyImath.PyImathTestC PROPERTIES ENVIRONMENT PYTHONPATH=$<TARGET_FILE_DIR:${PYIMATH_MODULE}>)
endif()

target_include_directories(PyImathTestC PUBLIC ${Python3_INCLUDE_DIRS} ${Boost_INCLUDE_DIRS})

set_target_properties(PyImathTestC PROPERTIES
  RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)

endif()

# Test of the python API.  Execute the test by invoking python
# with the script as an argument, with PATH and PYTHONPATH set properly.
  
if(TARGET ${PYIMATH_MODULE} AND TARGET ${PYIMATH_LIBRARY})
  add_test(NAME PyImath.PyImathTest
    COMMAND ${CMAKE_COMMAND} -E env
            "PYTHONPATH=$<TARGET_FILE_DIR:${PYIMATH_MODULE}>"
            "PATH=$<TARGET_FILE_DIR:${PYIMATH_LIBRARY}>:$ENV{PATH}"
            ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/pyImathTest.py
  )
endif()

#
# disable the self-assig warnings:
#
#   warning: explicitly assigning value of variable of type 'boost::python::self_ns::self_t' to itself [-Wself-assign-overloaded]
#        .def(self ^= self)
#

if(CMAKE_CXX_COMPILER_ID STREQUAL "AppleClang")
  set_source_files_properties(
    ${PYIMATH_TEST_SOURCES} 
    PROPERTIES COMPILE_FLAGS "-Wno-self-assign-overloaded"
  )
elseif(NOT CMAKE_CXX_COMPILER_ID STREQUAL "MSVC")
  set_source_files_properties(
    ${PYIMATH_TEST_SOURCES} 
    PROPERTIES COMPILE_FLAGS "-Wdeprecated-declarations"
  )
endif()


  

  
