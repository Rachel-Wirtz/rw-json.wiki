```c++
namespace json;
```
Contains the entire library.

# Types

## [basic_array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::array)
```cpp
using array    = basic_array<char>;
using warray   = basic_array<wchar_t>;
using u8array  = basic_array<char8_t>;
using u16array = basic_array<char16_t>;
using u32array = basic_array<char32_t>;
```
Defines the json array value type.

## [basic_boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::boolean)
```c++
using boolean    = basic_boolean<char>;
using wboolean   = basic_boolean<wchar_t>;
using u8boolean  = basic_boolean<char8_t>;
using u16boolean = basic_boolean<char16_t>;
using u32boolean = basic_boolean<char32_t>;
```
Defines the json boolean value type.

## [basic_deserializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::deserializer)
```c++
using deserializer    = basic_deserializer<char>;
using wdeserializer   = basic_deserializer<wchar_t>;
using u8deserializer  = basic_deserializer<char8_t>;
using u16deserializer = basic_deserializer<char16_t>;
using u32deserializer = basic_deserializer<char32_t>;
```
Deserializes values from json.

## [basic_null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null)
```c++
using null    = basic_null<char>;
using wnull   = basic_null<wchar_t>;
using u8null  = basic_null<char8_t>;
using u16null = basic_null<char16_t>;
using u32null = basic_null<char32_t>;
```
Defines the json null value type.

## [basic_number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::number)
```c++
using number    = basic_number<char>;
using wnumber   = basic_number<wchar_t>;
using u8number  = basic_number<char8_t>;
using u16number = basic_number<char16_t>;
using u32number = basic_number<char32_t>;
```
Defines the json number value type.

## [basic_object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::object)
```c++
using object    = basic_object<char>;
using wobject   = basic_object<wchar_t>;
using u8object  = basic_object<char8_t>;
using u16object = basic_object<char16_t>;
using u32object = basic_object<char32_t>;
```
Defines the json object value type.

## [basic_reader](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::reader)
```c++
using reader    = basic_reader<char>;
using wreader   = basic_reader<wchar_t>;
using u8reader  = basic_reader<char8_t>;
using u16reader = basic_reader<char16_t>;
using u32reader = basic_reader<char32_t>;
```
Defines the json reading grammar for all value types.

## [basic_serializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::serializer)
```c++
using serializer    = basic_serializer<char>;
using wserializer   = basic_serializer<wchar_t>;
using u8serializer  = basic_serializer<char8_t>;
using u16serializer = basic_serializer<char16_t>;
using u32serializer = basic_serializer<char32_t>;
```
Serializes values into json.

## [basic_string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::string)
```c++
using string    = basic_string<char>;
using wstring   = basic_string<wchar_t>;
using u8string  = basic_string<char8_t>;
using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
```
Defines the json string value type.

## [basic_variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::variant)
```c++
using variant    = basic_variant<char>;
using wvariant   = basic_variant<wchar_t>;
using u8variant  = basic_variant<char8_t>;
using u16variant = basic_variant<char16_t>;
using u32variant = basic_variant<char32_t>;
```
Defines a combined type for all json value types.

## [basic_writer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::writer)
```c++
using writer    = basic_writer<char>;
using wwriter   = basic_writer<wchar_t>;
using u8writer  = basic_writer<char8_t>;
using u16writer = basic_writer<char16_t>;
using u32writer = basic_writer<char32_t>;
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
    std::basic_ostream<Char, Traits>&, 
    const T&, 
    bool = false, 
    int = 0
) noexcept;
```
Offers simple serialization of a type into a stream.

**Parameters**
1) `std::basic_ostream<Char, Traits>&`\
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
    std::basic_string<Char, Traits, Allocator>&, 
    const T&, 
    bool = false, 
    int = 0
) noexcept;
```
Offers simple serialization of a type into a string.

**Parameters**
1) `std::basic_string<Char, Traits, Allocator>&`\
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
    std::basic_istream<Char, Traits>&, 
    T&
) noexcept;
```
Offers simple deserialization of a type from a stream.

**Parameters**
1) `std::basic_istream<Char, Traits>&`\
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
    const std::basic_string<Char, Traits, Allocator>&, 
    T&
) noexcept;
```
Offers simple deserialization of a type from a string.

**Parameters**
1) `const std::basic_string<Char, Traits, Allocator>&`\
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

Many requirements in the library express that a type has to fulfill [is_user_input](#is_user_input) against [basic_variant](#basic_variant). Variant in this context is meant literally. A user type doesn't have to use [basic_variant](#basic_variant). It just needs to provide one mapping for one of the library value types, because [basic_variant](#basic_variant) is mapped automatically in the same time. In the following example, we fullfill [is_user_input](#is_user_input) against [object](#basic_object), but automatically also against [variant](#basic_variant).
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

Many requirements in the library express that a type has to fulfill [is_user_output](#is_user_output) against [basic_variant](#basic_variant). Variant in this context is meant literally. A user type doesn't have to use [basic_variant](#basic_variant). It just needs to provide one mapping for one of the library value types, because [basic_variant](#basic_variant) is mapped automatically in the same time. In the following example, we fullfill [is_user_output](#is_user_output) against [object](#basic_object), but automatically also against [variant](#basic_variant).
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
Defines the requirements for a type to be used as input to `JArray` which is set according to the template specialization used for [basic_array](#basic_array).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type` alias
* `T::value_type` fulfills [is_user_input](#is_user_input) requirements against [basic_variant](#basic_variant)

## is_default_array_output
```c++
template<typename T, typename JArray>
concept is_default_array_output;
```
Defines the requirements for a type to be used as output from `JArray` which is set according to the template specialization used for [basic_array](#basic_array).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type` alias
* `T` defines `T::value_type& emplace_back()`
* `T::value_type` fulfills [is_user_output](#is_user_output) requirements against [basic_variant](#basic_variant)

## is_default_boolean_input
```c++
template<typename T, typename JBoolean>
concept is_default_boolean_input;
```
Defines the requirements for a type to be used as input to `JBoolean` which is set according to the template specialization used for [basic_boolean](#basic_boolean).

**Requirements are fulfilled if:**
* `T` is the same as `JBoolean::aliased_type`

## is_default_boolean_output
```c++
template<typename T, typename JBoolean>
concept is_default_boolean_output;
```
Defines the requirements for a type to be used as output from `JBoolean` which is set according to the template specialization used for [basic_boolean](#basic_boolean).

**Requirements are fulfilled if:**
* `T` is the same as `JBoolean::aliased_type`

## is_default_null_input
```c++
template<typename T, typename JNull>
concept is_default_null_input;
```
Defines the requirements for a type to be used as input to `JNull` which is set according to the template specialization used for [basic_null](#basic_null).

**Requirements are fulfilled if:**
* `T` is the same as `JNull::aliased_type`

## is_default_null_output
```c++
template<typename T, typename JNull>
concept is_default_null_output;
```
Defines the requirements for a type to be used as output from `JNull` which is set according to the template specialization used for [basic_null](#basic_null).

**Requirements are fulfilled if:**
* `T` is the same as `JNull::aliased_type`
## is_default_number_input
```c++
template<typename T, typename JNumber>
concept is_default_number_input;
```
Defines the requirements for a type to be used as input to `JNumber` which is set according to the template specialization used for [basic_number](#basic_number).

**Requirements are fulfilled if:**
* `T` is an arithmetic type
* `T` is not `bool`

## is_default_number_output
```c++
template<typename T, typename JNumber>
concept is_default_number_output;
```
Defines the requirements for a type to be used as output from `JNumber` which is set according to the template specialization used for [basic_number](#basic_number).

**Requirements are fulfilled if:**
* `T` is an arithmetic type
* `T` is not `bool`

## is_default_object_input
```c++
template<typename T, typename JObject>
concept is_default_object_input;
```
Defines the requirements for a type to be used as input to `JObject` which is set according to the template specialization used for [basic_object](#basic_object).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type`, `mapped_type` and `key_type` alias
* `JObject::key_type` is constructible from `T::key_type`
* `T::mapped_type` fulfills [is_user_input](#is_user_input) requirements against [basic_variant](#basic_variant)

## is_default_object_output
```c++
template<typename T, typename JObject>
concept is_default_object_output;
```
Defines the requirements for a type to be used as output from `JObject` which is set according to the template specialization used for [basic_object](#basic_object).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is a container with `begin` and `end` methods and defines a `value_type`, `mapped_type` and `key_type` alias
* `T` defines `std::pair<T::iterator, bool> insert_or_assign(T::key_type&&, T::mapped_type&&)`
* `T::key_type` is constructible from `JObject::key_type`
* `T::mapped_type` fulfills [is_user_output](#is_user_output) requirements against [basic_variant](#basic_variant)

## is_default_string_input
```c++
template<typename T, typename JString>
concept is_default_string_input;
```
Defines the requirements for a type to be used as input to `JString` which is set according to the template specialization used for [basic_string](#basic_string).

**Requirements are fulfilled if:**
* `T` fulfills [is_input](#is_input) requirements
* `JString::aliased_type` is constructible from `T`
* `T` is not `std::nullptr_t`

## is_default_string_output
```c++
template<typename T, typename JString>
concept is_default_string_output;
```
Defines the requirements for a type to be used as output from `JString` which is set according to the template specialization used for [basic_string](#basic_string).

**Requirements are fulfilled if:**
* `T` fulfills [is_output](#is_output) requirements
* `T` is constructible from `JString::aliased_type`

## is_default_variant_input
```c++
template<typename T, typename JVariant>
concept is_default_variant_input;
```
Defines the requirements for a type to be used as input to `JVariant` which is set according to the template specialization used for [basic_variant](#basic_variant).

**Requirements are fulfilled if:**
* `T` fullfills [is_user_input](#is_user_input) against any of the value types

## is_default_variant_output
```c++
template<typename T, typename JVariant>
concept is_default_variant_output;
```
Defines the requirements for a type to be used as output from `JVariant` which is set according to the template specialization used for [basic_variant](#basic_variant).

**Requirements are fulfilled if:**
* `T` fullfills [is_user_output](#is_user_output) against any of the value types

## is_variant_alternative
```c++
template<typename T, typename JVariant>
concept is_variant_alternative;
```
Determines if `T` is a type storable by `JVariant` which is set according to the template specialization used for [basic_variant](#basic_variant).

**Requirements are fulfilled if:**
* `T` is one of [basic_array](#basic_array), [basic_boolean](#basic_boolean), [basic_null](#basic_null), [basic_number](#basic_number), [basic_object](#basic_object) or [basic_string](#basic_string)

## is_writable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_writable;
```
Determines if `T` can be used with [basic_writer](#basic_writer).

**Requirements are fulfilled if:**
* `basic_ostream<Char, Traits>& basic_writer<Char, Traits, Allocator>::operator()(basic_ostream<Char, Traits>&, const T&)` is defined

## is_readable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_readable;
```
Determines if `T` can be used with [basic_reader](#basic_reader).

**Requirements are fulfilled if:**
* `basic_istream<Char, Traits>& basic_reader<Char, Traits, Allocator>::operator()(basic_istream<Char, Traits>&, T&) const` is defined

## is_serializable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_serializable;
```
Determines if `T` can be used with [basic_serializer](#basic_serializer).

**Requirements are fulfilled if:**
* `T` fulfills [is_writable](#is_writable) **or** [is_user_input](#is_user_input) requirements
* `T` is not a pointer or C-Style array type

## is_deserializable
```c++
template<typename T, typename Char, typename Traits, typename Allocator>
concept is_deserializable;
```
Determines if `T` can be used with [basic_deserializer](#basic_deserializer).

**Requirements are fulfilled if:**
* `T` fulfills [is_readable](#is_readable) **or** [is_user_output](#is_user_output) requirements
* `T` is not a pointer or C-Style array type