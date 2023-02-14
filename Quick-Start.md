C++ types can be mapped against the six different types of values [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null), [string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::string), [number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::number), [array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::array), [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object), [boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::boolean) and [variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::variant). 

The most interesting type of all might be the [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object) as it allows to simply map property names to their respective values. [variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::variant) on the other hand is the most powerful as it allows the user code to switch the value type stored as required and react to different values provided in different ways.

In order to map against one of the value types, the bitwise shift operators `operator<<` and `operator>>` are to be overloaded. The following example shows how we can map a Vector2 object against a [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object) value:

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

If we now want to serialize from and deserialize to it, we can make use of [serialize](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#serialize) and [deserialize](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#deserialize) which are namespace functions provided for quick use. See also [deserializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::deserializer) and [serializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::serializer).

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
In the above example we have mapped `Vector2<T>` against [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object). The library automatically maps `std::unique_ptr<Vector2<T>,...>` (respecting the deleter type used) and `std::shared_ptr<Vector2<T>>` as well:
```c++
int main() {
    bool serialize_with_indentation = true;

    std::optional<std::exception> error;
    std::string json_string{};

    {
        std::cout << "Serialized:\n";

        std::unique_ptr<Vector2<float>> vec2 = std::make_unique<Vector2<float>>(2.5f, 4.6f);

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

        std::unique_ptr<Vector2<float>> vec2{};
        error = rw::json::deserialize(json_string, vec2);
        if (error) {
            std::cout << "Error: " << error.value().what() << '\n';
            return EXIT_FAILURE;
        }

        std::cout << "x = " << vec2->x << '\n';
        std::cout << "y = " << vec2->y << '\n';
    }

    return EXIT_SUCCESS;
}
```
Note in the deserialization step, where we provide a `std::unique_ptr<Vector2<float>>` initialized to `nullptr`. For pointer types, the library checks if the deserialized type is [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null). In this case the pointer is resetted if initialized or nothing is done if the pointer equals `nullptr`. If the deserialized type is not [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null), the library initializes the pointer. It then uses the dereferenced pointer to deserialize further. 

In the same way, when serializing from a pointer type the resulting output is [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null) if the pointer equals `nullptr`. Otherwise, the dereferenced pointer is used to serialize further. Therefor pointers act as the "nullable" type. Raw pointers are not supported by default.