```c++
namespace json;
```
Contains the entire library, all its functions and objects.

# Types

## [basic_array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::array)
`class`\
Defines the json array value type.

### Aliases
```cpp
using array    = basic_array<char>;
using warray   = basic_array<wchar_t>;
using u8array  = basic_array<char8_t>;
using u16array = basic_array<char16_t>;
using u32array = basic_array<char32_t>;
```

## [basic_boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::boolean)
`class`\
Defines the json boolean value type.

### Aliases
```c++
using boolean    = basic_boolean<char>;
using wboolean   = basic_boolean<wchar_t>;
using u8boolean  = basic_boolean<char8_t>;
using u16boolean = basic_boolean<char16_t>;
using u32boolean = basic_boolean<char32_t>;
```

## [basic_deserializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::deserializer)
`class`\
Deserializes values from json.

### Aliases
```c++
using deserializer    = basic_deserializer<char>;
using wdeserializer   = basic_deserializer<wchar_t>;
using u8deserializer  = basic_deserializer<char8_t>;
using u16deserializer = basic_deserializer<char16_t>;
using u32deserializer = basic_deserializer<char32_t>;
```

## [basic_null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::null)
`class`\
Defines the json null value type.

### Aliases
```c++
using null    = basic_null<char>;
using wnull   = basic_null<wchar_t>;
using u8null  = basic_null<char8_t>;
using u16null = basic_null<char16_t>;
using u32null = basic_null<char32_t>;
```

## [basic_number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::number)
`class`\
Defines the json number value type.

### Aliases
```c++
using number    = basic_number<char>;
using wnumber   = basic_number<wchar_t>;
using u8number  = basic_number<char8_t>;
using u16number = basic_number<char16_t>;
using u32number = basic_number<char32_t>;
```

## [basic_object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::object)
`class`\
Defines the json object value type.

### Aliases
```c++
using object    = basic_object<char>;
using wobject   = basic_object<wchar_t>;
using u8object  = basic_object<char8_t>;
using u16object = basic_object<char16_t>;
using u32object = basic_object<char32_t>;
```

## [basic_reader](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::reader)
`class`\
Defines the json reading grammar for all value types.

### Aliases
```c++
using reader    = basic_reader<char>;
using wreader   = basic_reader<wchar_t>;
using u8reader  = basic_reader<char8_t>;
using u16reader = basic_reader<char16_t>;
using u32reader = basic_reader<char32_t>;
```

## [basic_serializer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::string)
`class`\
Serializes values into json.

### Aliases
```c++
using serializer    = basic_serializer<char>;
using wserializer   = basic_serializer<wchar_t>;
using u8serializer  = basic_serializer<char8_t>;
using u16serializer = basic_serializer<char16_t>;
using u32serializer = basic_serializer<char32_t>;
```

## [basic_string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json::string)
`class`\
Defines the json string value type.

### Aliases
```c++
using string    = basic_string<char>;
using wstring   = basic_string<wchar_t>;
using u8string  = basic_string<char8_t>;
using u16string = basic_string<char16_t>;
using u32string = basic_string<char32_t>;
```

## [basic_variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::variant)
`class`\
Defines a combined type for all json value types.

### Aliases
```c++
using variant    = basic_variant<char>;
using wvariant   = basic_variant<wchar_t>;
using u8variant  = basic_variant<char8_t>;
using u16variant = basic_variant<char16_t>;
using u32variant = basic_variant<char32_t>;
```

## [basic_writer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::writer)
`class`\
Defines the json writing grammar for all value types.

### Aliases
```c++
using writer    = basic_writer<char>;
using wwriter   = basic_writer<wchar_t>;
using u8writer  = basic_writer<char8_t>;
using u16writer = basic_writer<char16_t>;
using u32writer = basic_writer<char32_t>;
```

# Concepts

## inputable
`public` `static` `constexpr`
```c++
template<typename From, typename To = ...>
static constexpr bool inputable;
```
Concept to detect if a type `From` is mapped for input to the type `To`, so the following overload is defined:
```c++
To& operator<<(To&, const From&);
```

## outputable
`public` `static` `constexpr`
```c++
template<typename To, typename From = ...>
static constexpr bool outputable;
```
Concept to detect if a type `To` is mapped for output from the type `From`, so the following overload is defined:
```c++
const From& operator>>(const From&, To&);
```

## writable
`public` `static` `constexpr`
```c++
template<typename T>
static constexpr bool writable;
```
Concept to detect if type `T` has known json grammar for writing, so the following overload is defined:
```c++
std::basic_ostream& writer::operator()(std::basic_ostream&, const T&) const;
```

## readable
`public` `static` `constexpr`
```c++
template<typename T>
static constexpr bool readable;
```
Concept to detect if type `T` has known json grammar for reading, so the following overload is defined:
```c++
std::basic_istream& reader::operator()(std::basic_istream&, T&) const;
```