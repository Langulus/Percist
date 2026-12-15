cmake_minimum_required(VERSION 3.30)
project(LangulusPercist
   VERSION         1.0.0
   DESCRIPTION     "Langulus profiler utility"
   HOMEPAGE_URL    https://langulus.com
)

# Check if this project is built as standalone, or a part of something else 
if (PROJECT_IS_TOP_LEVEL OR NOT LANGULUS)
   set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
   set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/bin)
   set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY ${PROJECT_BINARY_DIR}/lib)
   include(LangulusUtilities.cmake)
   fetch_langulus_module(Logger GIT_TAG wip)
   fetch_langulus_module(CT GIT_TAG wip)
endif()

# Include profiler                                                            
if (LANGULUS_OPTION_BENCHMARK OR LANGULUS_OPTION_PROFILING)
   fetch_external_module(
       ctrack
       GIT_REPOSITORY  https://github.com/Epixu/ctrack.git
       GIT_TAG         persistence
       GIT_SHALLOW     TRUE
   )
   list(APPEND PERCIST_LIBRARIES ctrack)
endif()

add_langulus_component(LangulusPercist
   EMPTY
   SOURCES $<$<BOOL:${LANGULUS_OPTION_PROFILING}>:source/Profiler.cpp>
   INCLUDE_DIRECTORIES include
   COMPONENTS LangulusLogger
   INTERFACES LangulusCT
   LIBRARIES ${PERCIST_LIBRARIES}
)
