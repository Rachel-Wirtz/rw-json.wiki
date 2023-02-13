```c++
template<
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
class basic_reader;
```
Defines the grammar for when data is deserialized from json.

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
    typename basic_null<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes a null value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_null<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_string<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes a string value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_string<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_number<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes a number value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_number<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_array<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes an array value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_array<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_object<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes an object value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_object<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_boolean<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes a boolean value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_boolean<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.

***

```c++
template<typename ... DontCare>
std::basic_istream<Char, DontCare...>& operator()(
    std::basic_istream<Char, DontCare...>&, 
    typename basic_variant<Char, Traits, Allocator>::aliased_type&
) const;
```
Deserializes a variant value into json.

**Parameters**
1) `std::basic_istream<Char, DontCare...>&`\
The stream to use for reading.

2) `typename basic_variant<Char, Traits, Allocator>::aliased_type&`\
The value to be deserialized. Note that this is raw deserialization and we expect the underlying type.

**Returns**
- `std::basic_istream<Char, DontCare...>&`\
Reference to the stream used for reading.