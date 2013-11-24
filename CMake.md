### Whitespaces
* no tabs
* indenting 2 spaces

### Naming
* lower case for [commands](http://www.cmake.org/cmake/help/v2.8.11/cmake.html#section_Commands):
```cmake
if(A)
  command(...)
endif()
```
* upper case for command specifiers:
```cmake
list(APPEND list_var append_var)
```
* lower case for local variables (temps, params, ...):
```cmake
foreach(x ${ARGV})
  message(${x})
endforeach()
```
* upper case for global variables (like variables which Find-modules use/setup):
```cmake
include(ModuleA) # define MODULE_A_MODE
if(MODULE_A_MODE)
  command(...)
endif()
```
* lower case for function/macro names:
```cmake
macro(do_foo)
  command(...)
endmacro()

do_foo(...)
```
* no space between command and `(`:
```cmake
# 'if' is not a keyword, it's a command, like 'execute_process'
if(var1 EQUAL var2)
  command(...)
  command(...)
endif()
```

* enclose path with double quotes:
```cmake
sugar_foo(sources "./sources")
    # sources - local variable
    # "./sources" - some directory
```
