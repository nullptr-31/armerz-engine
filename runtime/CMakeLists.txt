add_executable(armerz-runtime)
add_executable(Armerz::Runtime ALIAS armerz-runtime)

target_sources(armerz-runtime
    PRIVATE
    src/main.cpp
)

set_target_properties(armerz-runtime
    PROPERTIES
    OUTPUT_NAME armerz-engine
)
