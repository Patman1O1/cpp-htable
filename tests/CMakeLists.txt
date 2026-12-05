# ── Google Test ──────────────────────────────────────────────────────────────
include(GoogleTest)
enable_testing()

# ───────────────────────────────────────────────────────────────────────────── 
# Target: cpp_htable_test
# Alias: collections::cpp_htable_test
# Type: Executable
# Dependencies: GTest::gtest_main,
#               GTest::gmock_main,
#               collections::cpp_htable_headers
# ─────────────────────────────────────────────────────────────────────────────
# Target definition
add_executable(cpp_htable_test)

# Target alias
add_executable(collections::cpp_htable_test
    ALIAS cpp_htable_test
)

# Target sources
target_sources(cpp_htable_test
    PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/cpp_htable_test.cpp
)

# Target dependencies
target_link_libraries(cpp_htable_test
    PRIVATE
        collections::cpp_htable_headers
        GTest::gtest_main
        GTest::gmock_main
)

# Test discovery
gtest_discover_tests(cpp_htable_test)
