add_executable(Barrier Barrier.cpp)
target_link_libraries(Barrier ql_library ${QL_THREAD_LIBRARIES})
target_compile_definitions(Barrier PRIVATE BOOST_TIMER_ENABLE_DEPRECATED)
