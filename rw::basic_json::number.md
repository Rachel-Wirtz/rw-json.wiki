```c++
struct number;
```
Defines the "string" value.

# Members

## _Value
`private`
```c++
std::double_t _Value;
```
The stored value.

# Methods

## operator<<
`public`
```c++
number& operator<<(const T&);
```
Creates the mapping to take numeric types as input.

**Parameters**
1) `const T&`\
Specifies the value to assign from. `T` can be any arithmetic type except `bool`.

**Returns**
- `number&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
const number& operator>>(T&) const;
```
Creates the mapping to provide numeric values as output.

**Parameters**
1) `T&`\
Specifies the value to assign to. `T` can be any arithmetic type except `bool`.

**Returns**
- `const number&`\
The instance which was assigned from.

## value
`public` `const` `noexcept`
```c++
const std::double_t& value(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const std::double_t&`\
Reference to the value stored.

***
`public` `noexcept`
```c++
std::double_t& value(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `std::double_t&`\
Reference to the value stored.