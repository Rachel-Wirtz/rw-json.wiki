```c++
template<typename Char, typename Traits, typename Allocator>
class basic_boolean;

using boolean    = basic_boolean<char>;
using wboolean   = basic_boolean<wchar_t>;
using u8boolean  = basic_boolean<char8_t>;
using u16boolean = basic_boolean<char16_t>;
using u32boolean = basic_boolean<char32_t>;
```
Defines the boolean value type.

# Members

## _Value
`private`
```c++
bool _Value;
```
The stored value.

# Methods

## operator<<
`public` `noexcept`
```c++
boolean& operator<<(auto const&) noexcept;
```
Creates the mapping to take `bool` as input.

**Parameters**
1) `auto const&`\
Specifies the value to assign. Has to match `bool` exactly.

**Returns**
- `boolean&`\
The instance which was assigned to.

## operator>>
`public` `const` `noexcept`
```c++
const boolean& operator>>(auto&) const noexcept;
```
Creates the mapping to provide `bool` as output.

**Parameters**
1) `auto&`\
Specifies the value to assign to. Has to match `bool` exactly.

**Returns**
- `const boolean&`\
The instance which was assigned from.

## value
`public` `const` `noexcept`
```c++
const bool& value(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const bool&`\
Reference to the value stored.

***
`public` `noexcept`
```c++
bool& value(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `bool&`\
Reference to the value stored.