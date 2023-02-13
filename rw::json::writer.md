```c++
template<typename Char, typename Traits, typename Allocator>
class basic_writer;

using writer    = basic_writer<char>;
using wwriter   = basic_writer<wchar_t>;
using u8writer  = basic_writer<char8_t>;
using u16writer = basic_writer<char16_t>;
using u32writer = basic_writer<char32_t>;
```
Defines the grammar for when data is serialized into json.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Members

## _WithIndentation
`private`
```c++
bool _WithIndentation{ false };
```
Stores a switch to determine whether the output is to be formatted.

## _Indentation
`private`
```c++
int _Indentation{ 0 };
```
Stores a counter to determine the current level of indentation. One level of indentation represents one tabulator in the output.

# Methods

## basic_writer
`public` `noexcept`
```cpp
basic_writer(bool, int) noexcept;
```
Constructs a writer object.

**Parameters**
1) `bool`\
Specifies if the output is supposed to be formatted. Defaults to `false`.

2) `int`\
Specifies the initial level of indentation (1 level represents one tabulator). Defaults to `0`.

## operator()
`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_null<Char, Traits, Allocator>::aliased_type&);
```
Serializes a null value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_null<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_string<Char, Traits, Allocator>::aliased_type&);
```
Serializes a string value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_string<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_number<Char, Traits, Allocator>::aliased_type&);
```
Serializes a number value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_number<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_array<Char, Traits, Allocator>::aliased_type&);
```
Serializes an array value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_array<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_object<Char, Traits, Allocator>::aliased_type&);
```
Serializes an object value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_object<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_boolean<Char, Traits, Allocator>::aliased_type&);
```
Serializes a boolean value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_boolean<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

`public`
```c++
template<typename ... DontCare>
std::basic_ostream<Char, DontCare...>& operator()(std::basic_ostream<Char, DontCare...>&, const typename basic_variant<Char, Traits, Allocator>::aliased_type&);
```
Serializes a variant value into json.

**Parameters**
1) `std::basic_ostream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_variant<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_ostream<Char, DontCare...>&`\
Reference to the stream used for writing.

## to
`public`
```c++
template<typename T>
T& to(void);
```
Changes the writer to hold the alternative `T`. `T` has to match [is_writer_alternative](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_writer_alternative) requirements.

**Returns**
- `T&`\
The reference to the writer alternative `T` once created.

***

`public`
```c++
template<typename T>
T& to(T&&);
```
Changes the writer to hold the alternative `T`. `T` has to match [is_writer_alternative](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_writer_alternative) requirements.

**Parameters**
1) `T&&`\
A temporary `T` to initialized the writer with.

**Returns**
- `T&`\
The reference to the writer alternative `T` once created.