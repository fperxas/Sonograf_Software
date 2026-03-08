include_directories(src)
if(NOT APPLE)
    include_directories(i2c)
    add_executable(Sonograf main.cpp imageCapture.cpp imageRead.cpp physicalControls.cpp scManager.cpp i2c/i2c.cpp i2c/smbus.cpp)
else()
    add_executable(Sonograf main.cpp imageCapture.cpp imageRead.cpp physicalControls.cpp scManager.cpp)
endif()

# Set output directory for executable
set_target_properties(Sonograf PROPERTIES RUNTIME_OUTPUT_DIRECTORY "/usr/local/bin")
set_target_properties(Sonograf PROPERTIES OUTPUT_NAME "sonograf")

#if(NOT APPLE)
#    add_subdirectory(i2c)
#endif()

target_link_libraries(${PROJECT_NAME} raylib)
target_link_libraries(${PROJECT_NAME} ${OpenCV_LIBS})
target_link_libraries(${PROJECT_NAME} oscpack)

target_compile_definitions(Sonograf PRIVATE ASSET_BASE_DIR="/etc/sonograf")

install(TARGETS Sonograf DESTINATION /usr/local/bin)
install(DIRECTORY ${CMAKE_SOURCE_DIR}/assets/ DESTINATION /etc/sonograf/assets)
install(CODE "
    file(MAKE_DIRECTORY \"\$ENV{DESTDIR}/etc/sonograf/assets\")
    execute_process(COMMAND chown -R patch:patch \"\$ENV{DESTDIR}/etc/sonograf\")
    execute_process(COMMAND chmod -R 775 \"\$ENV{DESTDIR}/etc/sonograf\")
")

# Checks if OSX and links appropriate frameworks (Only required on MacOS)
if (APPLE)
    target_link_libraries(${PROJECT_NAME} "-framework IOKit")
    target_link_libraries(${PROJECT_NAME} "-framework Cocoa")
    target_link_libraries(${PROJECT_NAME} "-framework OpenGL")
endif()