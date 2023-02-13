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

# Methods

## basic_json
`protected` `constexpr` `noexcept`
```c++    
constexpr basic_json() noexcept;
```
Default constructor.

***

`protected` `constexpr` `noexcept`
```c++    
constexpr basic_json(const basic_json&) noexcept;
```
Copy constructor.

**Parameters**
1) `const basic_json&`\
Specifies from which instance to copy from.

***

`protected` `constexpr` `noexcept`
```c++    
constexpr basic_json(basic_json&&) noexcept;
```
Move constructor.

**Parameters**
1) `basic_json&&`\
Specifies which instance to move from.


## ~basic_json
`protected` `constexpr` `noexcept`
```c++
constexpr ~basic_json() noexcept;
```
The destructor is protected and defaulted.

## operator=
`protected` `constexpr` `noexcept`
```c++
constexpr basic_json& operator=(const basic_json&) noexcept;
```
Copy assignment operator.

**Parameters**
1) `const basic_json&`\
Specifies which instance to copy from.

**Returns**
- `basic_json&`\
The instance which was copied into.

***

`protected` `constexpr` `noexcept`
```c++
constexpr basic_json& operator=(basic_json&&) noexcept;
```
Move assignment operator.

**Parameters**
1) `basic_json&&`\
Specifies which instance to move from.

**Returns**
- `basic_json&`\
The instance which was moved into.

## serialize
`public` `static` `noexcept`
```c++
static std::optional<std::exception> serialize(std::basic_ostream&, const T&, bool = false, int = 0) noexcept;
```
Serializes a value into a stream.

**Parameters**
1) `std::basic_ostream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](#template-parameters) template parameter.

2) `const T&`\
Specifies the value to serialize. It needs to fulfill [inputable](#inputable) and/or [writeable](#writable) requirements and is not allowed to be a pointer type.

3) `bool`\
Defines if the output should be formatted (spaces, new lines, tabulators, etc.). Defaults to `false`.

4) `int`\
If the output is specified to be formatted it specifies the starting indentation level. 1 indentation level = 1 tabulator. Defaults to `0`.

**Returns**
- `std::optional<std::exception>`\
Exceptions thrown in the serialization process are catched and returned, if any.

***

`public` `static` `noexcept`
```c++
static std::optional<std::exception> serialize(std::basic_string&, const T&, bool = false, int = 0) noexcept;
```
Serializes a value into a string.

**Parameters**
1) `std::basic_string&`\
Specifies the string from which to read from. The strings's character type needs to match the [Char](#template-parameters) template parameter.

2) `const T&`\
Specifies the value to serialize. It needs to fulfill [inputable](#inputable) and/or [writeable](#writable) requirements and is not allowed to be a pointer type.

3) `bool`\
Defines if the output should be formatted (spaces, new lines, tabulators, etc.). Defaults to `false`.

4) `int`\
If the output is specified to be formatted it specifies the starting indentation level. 1 indentation level = 1 tabulator. Defaults to `0`.

**Returns**
- `std::optional<std::exception>`\
Exceptions thrown in the serialization process are catched and returned, if any.

## deserialize
`public` `static` `noexcept`
```c++
static std::optional<std::exception> deserialize(std::basic_istream&, T&) noexcept;
```
Deserializes a value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The streams's character type needs to match the [Char](#template-parameters) template parameter.

2) `T&`\
Specifies the value to serialize. It needs to fulfill [outputable](#outputable) and/or [readable](#reable) requirements and is not allowed to be a pointer type.

**Returns**
- `std::optional<std::exception>`\
Exceptions thrown in the deserialization process are catched and returned, if any.

***

`public` `static` `noexcept`
```c++
static std::optional<std::exception> deserialize(const std::basic_string&, T&) noexcept;
```
Deserializes a value from a string.

**Parameters**
1) `const std::basic_string&`\
Specifies the string from which to read from. The strings's character type needs to match the [Char](#template-parameters) template parameter.

2) `T&`\
Specifies the value to serialize. It needs to fulfill [outputable](#outputable) and/or [readable](#readable) requirements and is not allowed to be a pointer type.

**Returns**
- `std::optional<std::exception>`\
Exceptions thrown in the deserialization process are catched and returned, if any.