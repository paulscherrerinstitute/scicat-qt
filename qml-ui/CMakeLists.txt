cmake_minimum_required(VERSION 3.21)

if(NOT DEFINED SCICAT_VERSION)
    set(SCICAT_VERSION "0.0.0" CACHE STRING "SciCat application version")
endif()

project(SciCatQml
    VERSION "${SCICAT_VERSION}"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Qt6 6.8 REQUIRED COMPONENTS
    Core
    Concurrent
    Gui
    Network
    Qml
    Quick
    QuickControls2
    QuickDialogs2
    Svg
)

qt_standard_project_setup(REQUIRES 6.8)

option(SCICAT_QML_TESTS "Build the tests of the Qt Quick GUI" ON)
option(SCICAT_QML_INSTALL_LAUNCHER "Linux: also install a /usr/bin/SciCatQml symlink to the installed app" OFF)
set(SCICAT_PACKAGE_RELEASE "1" CACHE STRING "RPM package release")
set(SCICAT_PACKAGE_SUFFIX "${CMAKE_SYSTEM_PROCESSOR}" CACHE STRING "Package filename suffix")

add_subdirectory(src/core)
add_subdirectory(src/SciCat/Backend)
add_subdirectory(src/SciCat/Ui)
add_subdirectory(src/SciCat/App)
add_subdirectory(src/app)

if(SCICAT_QML_TESTS)
    find_package(Qt6 6.8 REQUIRED COMPONENTS Test)
    enable_testing()
    add_subdirectory(tests)
endif()

# RPM against the distribution's Qt (EL9 ships Qt >= 6.8); named scicat-qml so it installs beside the Widgets "scicat"
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    set(CPACK_PACKAGE_NAME "scicat-qml")
    set(CPACK_PACKAGE_VENDOR "Paul Scherrer Institute")
    set(CPACK_PACKAGE_CONTACT "Paul Scherrer Institute")
    set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "SciCat GUI for archiving and retrieving data (Qt Quick)")
    set(CPACK_PACKAGE_VERSION "${SCICAT_VERSION}")
    set(CPACK_PACKAGE_FILE_NAME "${CPACK_PACKAGE_NAME}-${CPACK_PACKAGE_VERSION}-${SCICAT_PACKAGE_SUFFIX}")
    set(CPACK_GENERATOR "RPM")
    set(CPACK_PACKAGING_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")
    set(CPACK_RPM_FILE_NAME "RPM-DEFAULT")
    set(CPACK_RPM_PACKAGE_RELEASE "${SCICAT_PACKAGE_RELEASE}")
    set(CPACK_RPM_PACKAGE_AUTOREQ ON)
    # the QML modules (QtQuick.Controls, Dialogs, ...) are loaded at run time, so automatic requirements miss them
    set(CPACK_RPM_PACKAGE_REQUIRES "qt6-qtdeclarative >= 6.8, qt6-qtsvg")
    include(CPack)
endif()
