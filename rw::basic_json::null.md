```c++
struct null;
```
Defines the "null" value.

# Members

## _Value
`private`
```c++
std::nullptr_t _Value;
```
The stored value.

# Methods

## operator<<
`public` `noexcept`
```c++
null& operator<<(std::same_as<std::nullptr_t> auto const&) noexcept;
```
Creates the mapping to take `std::nullptr_t` as input.

**Parameters**
1) `std::same_as<std::nullptr_t> auto const&`\
Specifies the value to assign. Has to match `std::nullptr_t` exactly.

**Returns**
- `null&`\
The instance which was assigned to.

## operator>>
`public` `const` `noexcept`
```c++
const null& operator>>(std::same_as<std::nullptr_t> auto&) const noexcept;
```
Creates the mapping to provide `std::nullptr_t` as output.

**Parameters**
1) `std::same_as<std::nullptr_t> auto&`\
Specifies the value to assign to. Has to match `std::nullptr_t` exactly.

**Returns**
- `const null&`\
The instance which was assigned from.

## value
`public` `const` `noexcept`
```c++
const std::nullptr_t& value(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const std::nullptr_t&`\
Reference to the value stored.

***
`public` `noexcept`
```c++
std::nullptr_t& value(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `std::nullptr_t&`\
Reference to the value stored.