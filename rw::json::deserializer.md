```c++
template<
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
class basic_deserializer;
```
Deserializes values from json.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Methods

## operator()
```cpp
template<typename T, typename ... DontCare>
basic_deserializer& operator()(
    std::basic_istream<Char, DontCare...>&, 
    T&
) noexcept;
```
Deserializes of a type from a stream.

**Parameters**
1) `std::basic_istream<Char, Traits>&`\
Reference to the stream to use for reading.

2) `T&`\
Reference to the value to deserialize. Has to fulfill [is_deserializable](#is_deserializable) requirements.

**Returns**
- `basic_deserializer&`\
Reference to the deserializer instance used.

***

```cpp
template<typename T, typename ... DontCare> requires is_deserializable<T, Char, Traits, Allocator>
basic_deserializer& operator()(
    const std::basic_string<Char, DontCare...>&,
    T& value
) noexcept;
```
Deserializes a type from a string.

**Parameters**
1) `const std::basic_string<Char, Traits, Allocator>&`\
Reference to the string to use for reading.

2) `T&`\
Reference to the value to deserialize. Has to fulfill [is_deserializable](#is_deserializable) requirements.

**Returns**
- `basic_deserializer&`\
Reference to the deserializer instance used.

## operator bool
```c++
operator bool() const noexcept;
```
Determines the error state of the last deserialization process.

**Returns**
- `bool`\
`true` if no error has occurred, `false` otherwise.

## error
```c++
const std::exception& error(void) const;
```
Enables access to the stored error value.

**Returns**
- `const std::exception&`\
Reference to the error value stored. Guaranteed to throw if no error is stored.