```c++
template<typename Char, typename Traits = std::char_traits<Char>, typename Allocator = std::allocator<Char>>
struct basic_json;
```
Contains the entire library, all its functions and objects.

# Template Parameters

## Char
Defines which character type the entire library uses.

## Traits
Defines which character traits the entire library uses. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator the entire library uses. Sub types might rebind the allocator from Char to their respective value type. Defaults to `std::allocator<Char>`.


# Members

## inputable
```c++
template<typename From, typename To = variant>
static constexpr bool inputable;
```
Concept to detect if a type `From` is mapped for input to the type `To`, so the following overload is defined:
```c++
To& operator<<(To&, const From&);
```

## outputable
```c++
template<typename To, typename From = variant>
static constexpr bool outputable;
```
Concept to detect if a type `To` is mapped for output from the type `From`, so the following overload is defined:
```c++
const From& operator>>(const From&, To&);
```

## writable
```c++
template<typename T>
static constexpr bool writable;
```
Concept to detect if type `T` has known json grammar for writing, so the following overload is defined:
```c++
std::basic_ostream& writer::operator()(std::basic_ostream&, const T&) const;
```

## readable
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
```c++    
protected: 
basic_json() = default;
```
The default constructor is protected and defaulted.
***

```c++    
protected: 
basic_json(const basic_json&) = default;
```
The copy constructor is protected and defaulted.
***

```c++    
protected: 
basic_json(basic_json&&) = default;
```
The move constructor is protected and defaulted.

## ~basic_json
```c++
protected: 
~basic_json() = default;
```
The destructor is protected and defaulted.

## operator=
```c++
protected: 
basic_json& operator=(const basic_json&) = default;
```
The copy assignment operator is protected and defaulted.
***

```c++
protected: 
basic_json& operator=(basic_json&&) = default;
```
The move assignment operator is protected and defaulted.

## serialize
```c++
template<typename T, typename StreamTraits> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> serialize(std::basic_ostream<Char, StreamTraits>& os, const T& value, bool use_indents = false, int indent_level = 0) noexcept;
```
Serializes a value from a stream.
### Parameters
`std::basic_ostream& os`\
Specifies the stream from which to read from. The stream's character type needs to match libraries [Char](#char) template parameter.

`const T& value`\
Specifies the value to serialize. It needs to fulfill [inputable](#inputable) and/or [writeable](#writable) requirements and is not allowed to be a pointer type.

`bool use_indents`\
Defines if the output should be formatted (spaces, new lines, tabulators, etc.)

`int indent_level`\
If the output is specified to be formatted it specifies the starting indentation level. 1 indentation level = 1 tabulator.

### Returns
`std::optional<std::exception>`\
Exceptions thrown in the serialization process are catched and returned, if any.

## serialize
Serializes a value from a string.
```c++
template<typename T, typename StringTraits, typename StringAllocator> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> serialize(std::basic_string<Char, StringTraits, StringAllocator>& str, const T& value, bool use_indents = false, int indent_level = 0) noexcept;
```
### Parameters
`std::basic_string& str`\
Specifies the string from which to read from. The strings's character type needs to match libraries [Char](#char) template parameter.

`const T& value`\
Specifies the value to serialize. It needs to fulfill [inputable](#inputable) and/or [writeable](#writable) requirements and is not allowed to be a pointer type.

`bool use_indents`\
Defines if the output should be formatted (spaces, new lines, tabulators, etc.)

`int indent_level`\
If the output is specified to be formatted it specifies the starting indentation level. 1 indentation level = 1 tabulator.

### Returns
`std::optional<std::exception>`\
Exceptions thrown in the serialization process are catched and returned, if any.

## deserialize
1) Deserializes from `is` into `value` which type has to either be `readable` or `outputable`. `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StreamTraits> requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> deserialize(std::basic_istream<Char, StreamTraits>& is, T& value) noexcept;
```
***
2) Deserializes from `str` into `value` which type has to either be `readable` or `outputable`. `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StringTraits, typename StringAllocator>  requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> deserialize(const std::basic_string<Char, StringTraits, StringAllocator>& str, T& value) noexcept;
```


# Types

## [array](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::array)
Defines the json array value type.
```c++
struct array;
```

## [boolean](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::boolean)
Defines the json boolean value type.
```c++
struct boolean;
```

## [null](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::null)
Defines the json null value type.
```c++
struct null;
```

## [number](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::number)
Defines the json number value type.
```c++
struct number;
```

## [object](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::object)
Defines the json object value type.
```c++
struct object;
```

## [reader](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::reader)
Defines the json reading grammar for all value types.
```c++
struct reader;
```

## [string](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::string)
Defines the json string value type.
```c++
struct string;
```

## [variant](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::variant)
Defines a combined type for all json value types.
```c++
struct variant;
```

## [writer](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json::writer)
Defines the json writing grammar for all value types.
```c++
struct writer;
```