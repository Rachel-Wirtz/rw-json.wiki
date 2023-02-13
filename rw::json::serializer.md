```c++
template<
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
class basic_serializer;
```
Serializes values to json.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Methods

## basic_serializer
```cpp
basic_serializer(bool = false, int = 0) noexcept;
```
Constructs a serializer object.

**Parameters**
1) `bool`\
Specifies if the output is supposed to be formatted. Defaults to `false`.

2) `int`\
Specifies the initial level of indentation (1 level represents one tabulator). Defaults to `0`.

## operator()
```cpp
template<typename T, typename ... DontCare>
basic_serializer& operator()(
    std::basic_ostream<Char, DontCare...>&, 
    const T&
) noexcept;
```
Serializes of a type into a stream.

**Parameters**
1) `std::basic_ostream<Char, Traits>&`\
Reference to the stream to use for writing.

2) `const T&`\
Reference to the value to serialize. Has to fulfill [is_serializable](#is_serializable) requirements.

**Returns**
- `basic_serializer&`\
Reference to the serializer instance used.

***

```cpp
template<typename T, typename ... DontCare>
basic_serializer& operator()(
    std::basic_string<Char, DontCare...>&, 
    const T&
) noexcept;
```
Serializes a type into a string.

**Parameters**
1) `std::basic_string<Char, Traits, Allocator>&`\
Reference to the string to use for writing.

2) `const T&`\
Reference to the value to serialize. Has to fulfill [is_serializable](#is_serializable) requirements.

**Returns**
- `basic_serializer&`\
Reference to the serializer instance used.

## operator bool
```c++
operator bool() const noexcept;
```
Determines the error state of the last serialization process.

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