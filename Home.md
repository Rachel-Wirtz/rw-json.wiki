Hello and glad you found your way to rw-json!

## Introduction

rw-json in the current stage is designed to take input, store it, and output it. This works in the same way for both, serialization and deserialization. This causes a memory overhead, but offers also a certain amount of safety in terms of object lifetimes. Once a value is moved into the library, it doesn't matter if the source object was destroyed in the mean time.

<br>

## Terminology

You will find that the documentation speaks a lot about "mapping". In the context of the json library it refers to the existence of a conversion function from/to a json value type. The library offers so called "default" input and output mappings and the user code is allowed to provide "user" input and output mappings. More on that topic about input [here](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_user_input) and output [here](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_user_output).

<br>

## Design Choices

### Why do all objects have the same three template parameters?
JSON is a text based format, therefor we applied the template parameters that also `std::basic_string` uses to all of the object types. Those allow for consistency, easy extension and out of those we can derive any other type required (e.g. rebinding the allocators). 

### Why are values mapped using `operator<<` and `operator>>`?