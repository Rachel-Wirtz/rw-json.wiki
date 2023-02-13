```c++
namespace json;
```
Contains the entire library.

# Types

## [array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::array)
```cpp
using array    = array<char>;
using warray   = array<wchar_t>;
using u8array  = array<char8_t>;
using u16array = array<char16_t>;
using u32array = array<char32_t>;
```
Defines the json array value type.

## [boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::boolean)
```c++
using boolean    = boolean<char>;
using wboolean   = boolean<wchar_t>;
using u8boolean  = boolean<char8_t>;
using u16boolean = boolean<char16_t>;
using u32boolean = boolean<char32_t>;
```
Defines the json boolean value type.

## [deserializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::deserializer)
```c++
using deserializer    = deserializer<char>;
using wdeserializer   = deserializer<wchar_t>;
using u8deserializer  = deserializer<char8_t>;
using u16deserializer = deserializer<char16_t>;
using u32deserializer = deserializer<char32_t>;
```
Deserializes values from json.

## [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null)
```c++
using null    = null<char>;
using wnull   = null<wchar_t>;
using u8null  = null<char8_t>;
using u16null = null<char16_t>;
using u32null = null<char32_t>;
```
Defines the json null value type.

## [number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::number)
```c++
using number    = number<char>;
using wnumber   = number<wchar_t>;
using u8number  = number<char8_t>;
using u16number = number<char16_t>;
using u32number = number<char32_t>;
```
Defines the json number value type.

## [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object)
```c++
using object    = object<char>;
using wobject   = object<wchar_t>;
using u8object  = object<char8_t>;
using u16object = object<char16_t>;
using u32object = object<char32_t>;
```
Defines the json object value type.

## [reader](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::reader)
```c++
using reader    = reader<char>;
using wreader   = reader<wchar_t>;
using u8reader  = reader<char8_t>;
using u16reader = reader<char16_t>;
using u32reader = reader<char32_t>;
```
Defines the json reading grammar for all value types.

## [serializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::serializer)
```c++
using serializer    = serializer<char>;
using wserializer   = serializer<wchar_t>;
using u8serializer  = serializer<char8_t>;
using u16serializer = serializer<char16_t>;
using u32serializer = serializer<char32_t>;
```
Serializes values into json.

## [string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::string)
```c++
using string    = string<char>;
using wstring   = string<wchar_t>;
using u8string  = string<char8_t>;
using u16string = string<char16_t>;
using u32string = string<char32_t>;
```
Defines the json string value type.

## [variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::variant)
```c++
using variant    = variant<char>;
using wvariant   = variant<wchar_t>;
using u8variant  = variant<char8_t>;
using u16variant = variant<char16_t>;
using u32variant = variant<char32_t>;
```
Defines a combined type for all json value types.

## [writer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::writer)
```c++
using writer    = writer<char>;
using wwriter   = writer<wchar_t>;
using u8writer  = writer<char8_t>;
using u16writer = writer<char16_t>;
using u32writer = writer<char32_t>;
```
Defines the json writing grammar for all value types.

# Functions

## serialize
```cpp
template<
    typename T, 
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
inline std::optional<std::exception> serialize(
    std::ostream<Char, Traits>&, 
    const T&, 
    bool = false, 
    int = 0
) noexcept;
```
Offers simple serialization of a type into a stream.

**Parameters**
1) `std::ostream<Char, Traits>&`\
Reference to the stream to use for writing.

2) `const T&`\
Reference to the value to serialize. Has to fulfill [is_serializable](#is_serializable) requirements.

3) `bool`\
Determines if the output should be formatted. Defaults to `false`.

4) `int`\
Determines the initial indentation level to use (1 level = 1 tabulator). Defaults to `0`.

**Returns**
- `std::optional<std::exception>`\
Optional error value.

***
```cpp
template<
    typename T, 
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
inline std::optional<std::exception> serialize(
    std::string<Char, Traits, Allocator>&, 
    const T&, 
    bool = false, 
    int = 0
) noexcept;
```
Offers simple serialization of a type into a string.

**Parameters**
1) `std::string<Char, Traits, Allocator>&`\
Reference to the string to use for writing.

2) `const T&`\
Reference to the value to serialize. Has to fulfill [is_serializable](#is_serializable) requirements.

3) `bool`\
Determines if the output should be formatted. Defaults to `false`.

4) `int`\
Determines the initial indentation level to use (1 level = 1 tabulator). Defaults to `0`.

**Returns**
- `std::optional<std::exception>`\
Optional error value.

## deserialize
```cpp
template<
    typename T, 
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
inline std::optional<std::exception> deserialize(
    std::istream<Char, Traits>&, 
    T&
) noexcept;
```
Offers simple deserialization of a type from a stream.

**Parameters**
1) `std::istream<Char, Traits>&`\
Reference to the stream to use for reading.

2) `T&`\
Reference to the value to deserialize. Has to fulfill [is_deserializable](#is_deserializable) requirements.

**Returns**
- `std::optional<std::exception>`\
Optional error value.

***

```cpp
template<
    typename T, 
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
inline std::optional<std::exception> deserialize(
    const std::string<Char, Traits, Allocator>&, 
    T&
) noexcept;
```
Offers simple deserialization of a type from a string.

**Parameters**
1) `const std::string<Char, Traits, Allocator>&`\
Reference to the string to use for reading.

2) `T&`\
Reference to the value to deserialize. Has to fulfill [is_deserializable](#is_deserializable) requirements.

**Returns**
- `std::optional<std::exception>`\
Optional error value.

# Traits

## rebind_alloc
```cpp
template<typename Allocator, typename T>
struct rebind_alloc { using type = ...; };

template<typename Allocator, typename T>
using rebind_alloc_t = typename rebind_alloc<Allocator, T>::type;
```
Used to rebind allocators.

# Concepts

## is_input
```c++
template<typename T>
concept is_input;
```
Defines the requirements for a type to be used as input to the json library.

**Requirements are fulfilled if:**
* `T` is default constructible
* `T` is move constructible
* `T` is move assignable

## is_output
```c++
template<typename T>
concept is_output;
```
Defines the requirements for a type to be used for output from the json library.

**Requirements are fulfilled if:**
* `T` is default constructible
* `T` is move constructible
* `T` is move assignable

## is_user_input
```c++
template<typename In, typename Out>
concept is_user_input;
```
Determines if `Out` can take input from `In`.

**Requirements are fulfilled if:**
* `In` fulfills [is_input](#is_input) requirements
* `Out& operator<<(const In&)` or `Out& operator<<(Out&, const In&)` is defined

**Example**

Many requirements in the library express that a type has to fulfill [is_user_input](#is_user_input) against [variant](#variant). Variant in this context is meant literally. A user type doesn't have to use [variant](#variant). It just needs to provide one mapping for one of the library value types, because [variant](#variant) is mapped automatically in the same time. In the following example, we fullfill [is_user_input](#is_user_input) against [object](#object), but automatically also against [variant](#variant).
```c++
struct MyType { 
    int x{};
    friend rw::json::object& operator<<(rw::json::object& obj, const MyType& myType) {
        obj["x"] << myType.x;
        return obj;
    }
};
```

## is_user_output
```c++
template<typename Out, typename In>
concept is_user_output;
```
Determines if `Out` can take output from `In`.

**Requirements are fulfilled if:**
* `Out` fulfills [is_output](#is_output) requirements
* `const In& operator>>(Out&)` is defined or `const In& operator>>(const In&, Out&)`

**Example**

Many requirements in the library express that a type has to fulfill [is_user_output](#is_user_output) against [variant](#variant). Variant in this context is meant literally. A user type doesn't have to use [variant](#variant). It just needs to provide one mapping for one of the library value types, because [variant](#variant) is mapped automatically in the same time. In the following example, we fullfill [is_user_output](#is_user_output) against [object](#object), but automatically also against [variant](#variant).
```c++
struct MyType { 
    int x{};
    friend const rw::json::object& operator>>(const rw::json::object& obj, MyType& myType) {       
        obj["x"] >> myType.x;
        return obj;
    }
};
```

## is_default_array_input
```c++
template<typename T, typename JArray>
concept is_default_array_input;
```
Defines the requirements for a type to be used as input to `JArray` which is set according to the template specialization used for [array](#array).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type` alias
* `T::value_type` fulfills [is_user_input](#is_user_input) requirements against [variant](#variant)

## is_default_array_output
```c++
template<typename T, typename JArray>
concept is_default_array_output;
```
Defines the requirements for a type to be used as output from `JArray` which is set according to the template specialization used for [array](#array).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type` alias
* `T` defines `T::value_type& emplace_back()`
* `T::value_type` fulfills [is_user_output](#is_user_output) requirements against [variant](#variant)

## is_default_boolean_input
```c++
template<typename T, typename JBoolean>
concept is_default_boolean_input;
```
Defines the requirements for a type to be used as input to `JBoolean` which is set according to the template specialization used for [boolean](#boolean).

**Requirements are fulfilled if:**
* `T` is the same as `JBoolean::aliased_type`

## is_default_boolean_output
```c++
template<typename T, typename JBoolean>
concept is_default_boolean_output;
```
Defines the requirements for a type to be used as output from `JBoolean` which is set according to the template specialization used for [boolean](#boolean).

**Requirements are fulfilled if:**
* `T` is the same as `JBoolean::aliased_type`

## is_default_null_input
```c++
template<typename T, typename JNull>
concept is_default_null_input;
```
Defines the requirements for a type to be used as input to `JNull` which is set according to the template specialization used for [null](#null).

**Requirements are fulfilled if:**
* `T` is the same as `JNull::aliased_type`

## is_default_null_output
```c++
template<typename T, typename JNull>
concept is_default_null_output;
```
Defines the requirements for a type to be used as output from `JNull` which is set according to the template specialization used for [null](#null).

**Requirements are fulfilled if:**
* `T` is the same as `JNull::aliased_type`
## is_default_number_input
```c++
template<typename T, typename JNumber>
concept is_default_number_input;
```
Defines the requirements for a type to be used as input to `JNumber` which is set according to the template specialization used for [number](#number).

**Requirements are fulfilled if:**
* `T` is an arithmetic type
* `T` is not `bool`

## is_default_number_output
```c++
template<typename T, typename JNumber>
concept is_default_number_output;
```
Defines the requirements for a type to be used as output from `JNumber` which is set according to the template specialization used for [number](#number).

**Requirements are fulfilled if:**
* `T` is an arithmetic type
* `T` is not `bool`

## is_default_object_input
```c++
template<typename T, typename JObject>
concept is_default_object_input;
```
Defines the requirements for a type to be used as input to `JObject` which is set according to the template specialization used for [object](#object).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type`, `mapped_type` and `key_type` alias
* `JObject::key_type` is constructible from `T::key_type`
* `T::mapped_type` fulfills [is_user_input](#is_user_input) requirements against [variant](#variant)

## is_default_object_output
```c++
template<typename T, typename JObject>
concept is_default_object_output;
```
Defines the requirements for a type to be used as output from `JObject` which is set according to the template specialization used for [object](#object).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type`, `mapped_type` and `key_type` alias
* `T` defines `std::pair<T::iterator, bool> insert_or_assign(T::key_type&&, T::mapped_type&&)`
* `T::key_type` is constructible from `JObject::key_type`
* `T::mapped_type` fulfills [is_user_output](#is_user_output) requirements against [variant](#variant)

## is_default_string_input
```c++
template<typename T, typename JString>
concept is_default_string_input;
```
Defines the requirements for a type to be used as input to `JString` which is set according to the template specialization used for [string](#string).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `JString::aliased_type` is constructible from `T`
* `T` is not `std::nullptr_t`

## is_default_string_output
```c++
template<typename T, typename JString>
concept is_default_string_output;
```
Defines the requirements for a type to be used as output from `JString` which is set according to the template specialization used for [string](#string).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is constructible from `JString::aliased_type`

## is_default_variant_input
```c++
template<typename T, typename JVariant>
concept is_default_variant_input;
```
Defines the requirements for a type to be used as input to `JVariant` which is set according to the template specialization used for [variant](#variant).

**Requirements are fulfilled if:**
* `T` fullfills [is_user_input](#is_user_input) against any of the value types

## is_default_variant_output
```c++
template<typename T, typename JVariant>
concept is_default_variant_output;
```
Defines the requirements for a type to be used as output from `JVariant` which is set according to the template specialization used for [variant](#variant).

**Requirements are fulfilled if:**
* `T` fullfills [is_user_output](#is_user_output) against any of the value types

## is_variant_alternative
```c++
template<typename T, typename JVariant>
concept is_variant_alternative;
```
Determines if `T` is a type storable by `JVariant` which is set according to the template specialization used for [variant](#variant).

**Requirements are fulfilled if:**
* `T` is one of [array](#array), [boolean](#boolean), [null](#null), [number](#number), [object](#object) or [string](#string)

## is_writable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_writable;
```
Determines if `T` can be used with [writer](#writer).

**Requirements are fulfilled if:**
* `ostream<Char, Traits>& writer<Char, Traits, Allocator>::operator()(ostream<Char, Traits>&, const T&)` is defined

## is_readable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_readable;
```
Determines if `T` can be used with [reader](#reader).

**Requirements are fulfilled if:**
* `istream<Char, Traits>& reader<Char, Traits, Allocator>::operator()(istream<Char, Traits>&, T&) const` is defined

## is_serializable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_serializable;
```
Determines if `T` can be used with [serializer](#serializer).

**Requirements are fulfilled if:**
* `T` fulfills [is_writable](#is_writable) **or** [is_user_input](#is_user_input) requirements
* `T` is not a pointer or C-Style array type

## is_deserializable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_deserializable;
```
Determines if `T` can be used with [deserializer](#deserializer).

**Requirements are fulfilled if:**
* `T` fulfills [is_readable](#is_readable) **or** [is_user_output](#is_user_output) requirements
* `T` is not a pointer or C-Style array type