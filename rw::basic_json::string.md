```c++
struct string;
```
Defines the "string" value.

# Members

## _Value
`private`
```c++
std::basic_string _Value;
```
The stored value.

# Methods

## operator<<
`public`
```c++
string& operator<<(const T&);
```
Creates the mapping to take string types as input.

**Parameters**
1) `const T&`\
Specifies the value to assign from.

**Returns**
- `string&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
const string& operator>>(std::basic_string&) const;
```
Creates the mapping to provide `std::basic_string` as output.

**Parameters**
1) `std::basic_string&`\
Specifies the value to assign to.

**Returns**
- `const string&`\
The instance which was assigned from.

## value
`public` `const` `noexcept`
```c++
const std::basic_string& value(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const std::basic_string&`\
Reference to the value stored.

***
`public` `noexcept`
```c++
const std::basic_string& value(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `const std::basic_string&`\
Reference to the value stored.