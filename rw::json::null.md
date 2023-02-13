```c++
template<typename Char, typename Traits, typename Allocator>
class basic_null;

using null    = basic_null<char>;
using wnull   = basic_null<wchar_t>;
using u8null  = basic_null<char8_t>;
using u16null = basic_null<char16_t>;
using u32null = basic_null<char32_t>;
```
Defines the null value type.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Aliases

## aliased_type
`public`
```cpp 
using aliased_type = std::nullptr_t;
```
Represents the stored value's type.

# Members

## _Value
`private`
```c++
aliased_type _Value{};
```
Represents the stored value.

# Methods

## operator<<
`public`
```c++
template<typename T>
basic_null& operator<<(const T&);
```
Creates the input mapping for certain types to be recognized as null.

**Parameters**
1) `const T&`\
Specifies the value to assign. Has to match [is_native_null_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_null_input) requirements.

**Returns**
- `basic_null&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
template<typename T>
const basic_null& operator>>(T&) const;
```
Creates the output mapping for certain types to be recognized as null.

**Parameters**
1) `T&`\
Specifies the value to assign to. Has to match [is_native_null_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_null_output) requirements.

**Returns**
- `const basic_null&`\
The instance which was assigned from.

## get
`public` `const` `noexcept`
```c++
const aliased_type& get(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const aliased_type&`\
Reference to the value stored.

***
`public` `noexcept`
```c++
aliased_type& get(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `aliased_type&`\
Reference to the value stored.