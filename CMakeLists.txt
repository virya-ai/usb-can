cmake_minimum_required(VERSION 3.8)
project(usb_can C)

# A plain C tool, no ROS code: packaged so colcon builds it with the rest of
# Sensors_ws. `make` still builds it standalone. Run with `ros2 run usb_can canusb`.
find_package(ament_cmake REQUIRED)

add_executable(canusb canusb.c)
install(TARGETS canusb DESTINATION lib/${PROJECT_NAME})

ament_package()
