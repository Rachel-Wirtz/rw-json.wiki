## Quick Start

C++ types can be mapped against the six different types of values `rw::json::null`, `rw::json::string`, `rw::json::number`, `rw::json::array`, `rw::json::object`, `rw::json::boolean` and `rw::json::variant`. 

The most interesting type of all might be the `rw::json::object` as it allows to simply map property names to their respective values. `rw::json::variant` on the other hand is the most powerful as it allows the user code to switch the value type stored as required and react to different values provided in different ways.

In order to map against one of the value types, the bitwise shift operators `operator<<(...)` and `operator>>(...)` are to be overloaded. The following example shows how we can map a Vector2 object against a `rw::json::object` value:

```c++
#include "rw-json.hpp"

template<typename T> 
struct Vector2 {
    T x{};
    T y{};

    friend rw::json::object& operator<<(rw::json::object& obj, const Vector2& vec) {
        obj["x"] << vec.x;
        obj["y"] << vec.y;
        return obj;
    }

    friend const rw::json::object& operator>>(const rw::json::object& obj, Vector2& vec) {
        obj["x"] >> vec.x;
        obj["y"] >> vec.y;
        return obj;
    }
};
```

If we now want to serialize from and deserialize to it, we can make use of `rw::json::serialize` and `rw::json::deserialize`:

```c++
int main() {
    bool serialize_with_indentation = true;

    std::optional<std::exception> error;
    std::string json_string{};

    {
        std::cout << "Serialized:\n";

        Vector2<float> vec2{ 2.5f, 4.6f };

        error = rw::json::serialize(json_string, vec2, serialize_with_indentation);
        if (error) {
            std::cout << "Error: " << error.value().what() << '\n';
            return EXIT_FAILURE;
        }

        std::cout << json_string << '\n';
    }

    std::cout << '\n';

    {
        std::cout << "Deserialized:\n";

        Vector2<float> vec2{};
        error = rw::json::deserialize(json_string, vec2);
        if (error) {
            std::cout << "Error: " << error.value().what() << '\n';
            return EXIT_FAILURE;
        }

        std::cout << "x = " << vec2.x << '\n';
        std::cout << "y = " << vec2.y << '\n';
    }

    return EXIT_SUCCESS;
}
```
For which we can expect an output similar to:
```
Serialized:
{
    "x": 2.5,
    "y": 4.6
}

Deserialized:
x = 2.5
y = 4.6
```