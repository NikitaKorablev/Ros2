cmake_minimum_required(VERSION 3.8)
project(my_robot_pkg)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_python REQUIRED)
find_package(rclpy REQUIRED)

find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/SensorData.msg"
  # "srv/ComputeDistance.srv"
  # "action/Navigate.action"
)

ament_export_dependencies(rosidl_default_runtime)

install(PROGRAMS
  my_robot_pkg/sensor_publisher.py
  my_robot_pkg/sensor_subscriber.py
  # my_robot_pkg/distance_server.py
  # my_robot_pkg/distance_client.py
  # my_robot_pkg/navigate_server.py
  # my_robot_pkg/navigate_client.py

  DESTINATION lib/${PROJECT_NAME}
)

ament_package()