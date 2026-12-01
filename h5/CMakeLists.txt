cmake_minimum_required(VERSION 3.19)
project(h5 LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core)

qt_standard_project_setup()

qt_add_executable(h5
    main.cpp
    classb.h classb.cpp
    classA1.h classA1.cpp
    classa2.h classa2.cpp
)

target_link_libraries(h5
    PRIVATE
        Qt::Core
)

install(TARGETS h5
    BUNDLE  DESTINATION .
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
)
