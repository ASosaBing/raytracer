add_executable(raytracer raytracer.cpp)

target_link_libraries(raytracer PRIVATE project_headers)



add_custom_target(render 
  COMMAND raytracer > "${CMAKE_BINARY_DIR}/image.ppm"
  DEPENDS raytracer
  COMMENT "Generating output to image.ppm"
)
