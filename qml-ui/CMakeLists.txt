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
option(SCICAT_QML_INSTALL_LAUNCHER "Linux: also install a /usr/bin/SciCat symlink, a menu entry and its icon" OFF)
# Linux: a relocatable archive (bin/, lib/, plugins/, qml/, libexec/) that carries its own Qt, as the Widgets app does
option(SCICAT_BUNDLE_QT_RUNTIME "Linux: install the Qt libraries, plugins and QML modules together with the app" OFF)
set(SCICAT_BUNDLED_QT_LIBRARY_DIR "${QT6_INSTALL_PREFIX}/${QT6_INSTALL_LIBS}" CACHE PATH "Qt library directory to bundle")
set(SCICAT_BUNDLED_QT_PLUGIN_DIR "${QT6_INSTALL_PREFIX}/${QT6_INSTALL_PLUGINS}" CACHE PATH "Qt plugin directory to bundle")
set(SCICAT_BUNDLED_QT_QML_DIR "${QT6_INSTALL_PREFIX}/${QT6_INSTALL_QML}" CACHE PATH "Qt QML module directory to bundle")
# the official Qt binaries keep their own ICU next to the Qt libraries: add "libicu*.so*" when bundling those
set(SCICAT_BUNDLED_QT_LIBRARY_PATTERNS "libQt6*.so*" CACHE STRING "File patterns of the libraries to bundle from SCICAT_BUNDLED_QT_LIBRARY_DIR")
set(SCICAT_PACKAGE_GENERATORS "RPM" CACHE STRING "CPack package generators")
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

# RPM; named scicat like the Widgets package it replaces, so dnf upgrades an installed Widgets GUI to this one. The
# release RPMs bundle Qt (SCICAT_BUNDLE_QT_RUNTIME=ON), see below.
if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
    set(CPACK_PACKAGE_NAME "scicat")
    set(CPACK_PACKAGE_VENDOR "Paul Scherrer Institute")
    set(CPACK_PACKAGE_CONTACT "Paul Scherrer Institute")
    set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "SciCat GUI for archiving and retrieving data")
    set(CPACK_PACKAGE_VERSION "${SCICAT_VERSION}")
    # the files are named after the repository, scicat-qt; the package they install stays scicat
    set(scicat_package_file_base "scicat-qt-${CPACK_PACKAGE_VERSION}")
    set(CPACK_PACKAGE_FILE_NAME "${scicat_package_file_base}-${SCICAT_PACKAGE_SUFFIX}")
    set(CPACK_GENERATOR "${SCICAT_PACKAGE_GENERATORS}")
    set(CPACK_PACKAGING_INSTALL_PREFIX "${CMAKE_INSTALL_PREFIX}")
    set(CPACK_INCLUDE_TOPLEVEL_DIRECTORY ON)
    set(CPACK_RPM_FILE_NAME "${scicat_package_file_base}-${SCICAT_PACKAGE_RELEASE}.${CMAKE_SYSTEM_PROCESSOR}.rpm")
    set(CPACK_RPM_PACKAGE_RELEASE "${SCICAT_PACKAGE_RELEASE}")
    set(CPACK_RPM_PACKAGE_AUTOREQ ON)
    # the menu entry and icon (SCICAT_QML_INSTALL_LAUNCHER) go into folders that other packages own
    set(CPACK_RPM_EXCLUDE_FROM_AUTO_FILELIST_ADDITION
        /usr/share/applications /usr/share/icons /usr/share/icons/hicolor /usr/share/icons/hicolor/scalable
        /usr/share/icons/hicolor/scalable/apps)
    # no /usr/lib/.build-id links: the bundled scicat-cli can be the same binary as in the scicat-cli RPM, so both
    # packages would own the same link (pointing to different places) and could not be installed together
    set(scicat_rpm_defines "%define _build_id_links none")
    if(SCICAT_BUNDLE_QT_RUNTIME)
        # Qt (and the ICU of the official Qt binaries, when bundled) comes with the package: neither require it from
        # the system nor offer the bundled copies to other packages. The release RPMs do this on EL9 too, where EPEL
        # has a Qt >= 6.8: the code qmlcachegen compiles uses Qt's private API, so an RPM against the system Qt
        # requires exactly the Qt minor it was built with and breaks when the distribution updates Qt.
        if(SCICAT_BUNDLED_QT_LIBRARY_PATTERNS MATCHES "libicu")
            set(scicat_bundled_libs "Qt6.*|icu.*")
        else()
            set(scicat_bundled_libs "Qt6.*")
        endif()
        string(APPEND scicat_rpm_defines
            "\n%global __requires_exclude ^lib(${scicat_bundled_libs})\\\\.so.*$"
            "\n%global __provides_exclude_from ^${CMAKE_INSTALL_PREFIX}/(lib|plugins|qml)/.*$")
    else()
        # the QML modules (QtQuick.Controls, Dialogs, ...) are loaded at run time, so automatic requirements miss them.
        # The automatic ones also pin the Qt minor of the build (libQt6Qml.so.6(Qt_6.x_PRIVATE_API)), see above.
        set(CPACK_RPM_PACKAGE_REQUIRES "qt6-qtdeclarative >= 6.8, qt6-qtsvg")
    endif()
    set(CPACK_RPM_SPEC_MORE_DEFINE "${scicat_rpm_defines}")
    include(CPack)
endif()
