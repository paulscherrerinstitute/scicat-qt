# everything both executables share: start-up code, the style configuration and the three QML modules
qt_add_library(scicat_appmain STATIC
    appmain.cpp
    appmain.h
)

target_compile_definitions(scicat_appmain
    PRIVATE
        SCICAT_VERSION="${PROJECT_VERSION}"
)

target_include_directories(scicat_appmain
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}
)

qt_add_resources(scicat_appmain "scicat_controls_conf"
    PREFIX "/"
    FILES
        qtquickcontrols2.conf
)

target_link_libraries(scicat_appmain
    PUBLIC
        scicat_backend
        scicat_backendplugin
        scicat_uiplugin
        scicat_appplugin
        Qt6::Quick
        Qt6::QuickControls2
        # the logo is an SVG file: with Qt Svg linked, the deployment tools ship the plugin that reads it
        Qt6::Svg
)

set(scicat_macos_icon "${PROJECT_SOURCE_DIR}/resources/SciCat.icns")

if(APPLE)
    set_source_files_properties("${scicat_macos_icon}" PROPERTIES
        MACOSX_PACKAGE_LOCATION Resources
    )
    qt_add_executable(scicat_qml MACOSX_BUNDLE
        main.cpp
        "${scicat_macos_icon}"
    )
    set_target_properties(scicat_qml PROPERTIES
        MACOSX_BUNDLE_ICON_FILE "SciCat.icns"
        MACOSX_BUNDLE_BUNDLE_NAME "SciCat"
        MACOSX_BUNDLE_GUI_IDENTIFIER "ch.psi.scicat"
        MACOSX_BUNDLE_SHORT_VERSION_STRING "${PROJECT_VERSION}"
        MACOSX_BUNDLE_BUNDLE_VERSION "${PROJECT_VERSION}"
    )
elseif(WIN32)
    qt_add_executable(scicat_qml WIN32
        main.cpp
    )
else()
    qt_add_executable(scicat_qml
        main.cpp
    )
endif()

set_target_properties(scicat_qml PROPERTIES
    OUTPUT_NAME "SciCat"
)

target_link_libraries(scicat_qml
    PRIVATE
        scicat_appmain
)

# the bundled layout is fixed, bin/ next to lib/, plugins/, qml/ and libexec/ (RPATH, qt.conf and the scicat-cli
# lookup rely on it); GNUInstallDirs would turn bin into usr/bin for the archive's install prefix "/"
if(SCICAT_BUNDLE_QT_RUNTIME AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
    set(scicat_bindir bin)
else()
    set(scicat_bindir "${CMAKE_INSTALL_BINDIR}")
endif()

install(TARGETS scicat_qml
    BUNDLE DESTINATION .
    RUNTIME DESTINATION ${scicat_bindir}
)

if(SCICAT_BUNDLE_QT_RUNTIME AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
    foreach(dir IN ITEMS SCICAT_BUNDLED_QT_LIBRARY_DIR SCICAT_BUNDLED_QT_PLUGIN_DIR SCICAT_BUNDLED_QT_QML_DIR)
        if(NOT IS_DIRECTORY "${${dir}}")
            message(FATAL_ERROR "${dir} must point to an existing directory (is: '${${dir}}')")
        endif()
    endforeach()

    # DT_RPATH, not DT_RUNPATH: only DT_RPATH also applies to the libraries of plugins loaded later (platform,
    # Quick Controls styles), so they find the bundled Qt instead of the system's
    set_target_properties(scicat_qml PROPERTIES
        INSTALL_RPATH "$ORIGIN/../lib"
    )
    target_link_options(scicat_qml PRIVATE "LINKER:--disable-new-dtags")

    # shared libraries installed executable (install(DIRECTORY) defaults to 644): RPM derives the requirements only
    # from executable ELF files, so otherwise the system libraries the bundled Qt needs would be missing from them
    set(scicat_so_permissions
        OWNER_READ OWNER_WRITE OWNER_EXECUTE GROUP_READ GROUP_EXECUTE WORLD_READ WORLD_EXECUTE)
    set(scicat_library_patterns "")
    foreach(pattern IN LISTS SCICAT_BUNDLED_QT_LIBRARY_PATTERNS)
        list(APPEND scicat_library_patterns PATTERN "${pattern}")
    endforeach()
    install(DIRECTORY "${SCICAT_BUNDLED_QT_LIBRARY_DIR}/"
        DESTINATION lib
        FILE_PERMISSIONS ${scicat_so_permissions}
        FILES_MATCHING ${scicat_library_patterns}
    )
    # no SQL drivers: the app does not use Qt SQL, and the official Qt's Mimer/MySQL/ODBC drivers would make the RPM
    # require client libraries that EL8 does not have
    install(DIRECTORY "${SCICAT_BUNDLED_QT_PLUGIN_DIR}/"
        DESTINATION plugins
        FILE_PERMISSIONS ${scicat_so_permissions}
        FILES_MATCHING PATTERN "*.so"
        PATTERN "sqldrivers" EXCLUDE
    )
    install(DIRECTORY "${SCICAT_BUNDLED_QT_QML_DIR}/"
        DESTINATION qml
        PATTERN "*.so" PERMISSIONS ${scicat_so_permissions}
    )
    # points Qt at ../plugins and ../qml
    install(FILES "${PROJECT_SOURCE_DIR}/packaging/qt.conf"
        DESTINATION ${scicat_bindir}
    )
endif()

# SCICAT_BUNDLE_CLI=ON: download scicat-cli (checksum-verified) and ship it next to the app, as the Widgets app does
set(SCICAT_CLI_TARGET scicat_qml)
include("${PROJECT_SOURCE_DIR}/../cmake/SciCatCli.cmake")

# Linux packages install under their own prefix (/opt/scicat) and put a symlink on the PATH. The app resolves
# the symlink (/proc/self/exe), so it still finds the bundled scicat-cli in <prefix>/libexec/scicat.
if(SCICAT_QML_INSTALL_LAUNCHER AND CMAKE_SYSTEM_NAME STREQUAL "Linux")
    set(scicat_launcher "${CMAKE_CURRENT_BINARY_DIR}/launcher/SciCat")
    file(MAKE_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}/launcher")
    file(CREATE_LINK "${CMAKE_INSTALL_FULL_BINDIR}/SciCat" "${scicat_launcher}" SYMBOLIC)
    install(FILES "${scicat_launcher}" DESTINATION /usr/bin)
    # the application menu entry and its icon; the desktop file name is the app's desktopFileName (appmain.cpp), so
    # Wayland shows this icon for the window too
    install(FILES "${PROJECT_SOURCE_DIR}/packaging/scicat.desktop" DESTINATION /usr/share/applications)
    install(FILES "${PROJECT_SOURCE_DIR}/resources/SciCat_logo_icon.svg"
        DESTINATION /usr/share/icons/hicolor/scalable/apps
        RENAME scicat.svg
    )
endif()
