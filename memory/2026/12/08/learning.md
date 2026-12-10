# Learn

- Cmake 基本命令
```cmake
add_library(mylib math.cpp)
target_include_directories(mylib PUBLIC ${PROJECT_SOURCE_DIR}/include)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE mylib)

message(WARNING "something")

add_test(NAME math_test COMMAND test_math)
```

```bash
cmake -S . -B build -G Ninja
ctest --test-dir build # 到目标目录执行注册的测试 math_test
cmake --install build 
```

- Cpp
```cpp
vector<int> v = {10, 20, 30};
//                ↑       ↑
//             front()   back()
//             begin()   (end() 在 30 的后面)

v.front()  →  10           (元素值/引用)
v.back()   →  30           (元素值/引用)
*v.begin() →  10           (解引用迭代器得元素)
v.begin()  →  迭代器(指向10)
v.end()    →  迭代器(指向30后面)
```