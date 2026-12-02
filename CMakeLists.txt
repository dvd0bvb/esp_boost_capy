file(GLOB_RECURSE CAPY_SRCS "capy/src/*.cpp" "src/*.c")

idf_component_register(
  SRCS
    ${CAPY_SRCS}
  INCLUDE_DIRS
    "capy/include"
  REQUIRES
    cxx
    pthread
    vfs
)

target_include_directories(${COMPONENT_LIB} PRIVATE "capy")
