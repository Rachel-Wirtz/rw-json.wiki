```c++
template<typename Char, typename Traits, typename Allocator>
class basic_reader;

using reader    = basic_reader<char>;
using wreader   = basic_reader<wchar_t>;
using u8reader  = basic_reader<char8_t>;
using u16reader = basic_reader<char16_t>;
using u32reader = basic_reader<char32_t>;
```
Defines the grammar for when data is serialized into json.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Methods

## operator()
```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_null<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes a null value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_null<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_string<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes a string value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_string<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_number<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes a number value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_number<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_array<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes an array value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_array<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_object<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes an object value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_object<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_boolean<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes a boolean value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_boolean<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    const typename basic_variant<Char, Traits, Allocator>::aliased_type&
) const;
```
Serializes a variant value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for writing.

2) `const typename basic_variant<Char, Traits, Allocator>::aliased_type&`\
The value to be serialized. Note that this is raw serialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for writing.