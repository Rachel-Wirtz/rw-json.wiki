```c++
struct boolean;
```
Defines the "boolean" value.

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