```c++
template<typename Char, typename Traits = std::char_traits<Char>, typename Allocator = std::allocator<Char>>
struct basic_json;
```
Contains the entire library, all its functions and objects.

<a name="template-parameters">**Template Parameters**
1) `Char`\
Defines which character type the entire library uses.

2) `Traits`\
Defines which character traits the entire library uses. Defaults to `std::char_traits<Char>`.

3) `Allocator`\
Defines which allocator the entire library uses. Sub types might rebind the allocator from Char to their respective value type. Defaults to `std::allocator<Char>`.


# Members

## inputable
`public` `static` `constexpr`
```c++
template<typename From, typename To = variant>
static constexpr bool inputable;
```
Concept to detect if a type `From` is mapped for input to the type `To`, so the following overload is defined:
```c++
To& operator<<(To&, const From&);
```

## outputable
`public` `static` `constexpr`
```c++
template<typename To, typename From = variant>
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
template<typename T,...> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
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
template<typename T,...> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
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
template<typename T,...> requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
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
template<typename T,...>  requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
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


# Types

## [array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::array)
`public` `struct`\
Defines the json array value type.

## [boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::boolean)
`public` `struct`\
Defines the json boolean value type.

## [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::null)
`public` `struct`\
Defines the json null value type.

## [number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::number)
`public` `struct`\
Defines the json number value type.

## [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::object)
`public` `struct`\
Defines the json object value type.

## [reader](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::reader)
`public` `struct`\
Defines the json reading grammar for all value types.

## [string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::string)
`public` `struct`\
Defines the json string value type.

## [variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::variant)
`public` `struct`\
Defines a combined type for all json value types.

## [writer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::writer)
`public` `struct`\
Defines the json writing grammar for all value types.