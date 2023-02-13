```c++
template<typename Char, typename Traits, typename Allocator>
class basic_variant;

using variant    = basic_variant<char>;
using wvariant   = basic_variant<wchar_t>;
using u8variant  = basic_variant<char8_t>;
using u16variant = basic_variant<char16_t>;
using u32variant = basic_variant<char32_t>;
```
Defines the variant value type.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Aliases

## value_type
`public`
```cpp
using value_type = basic_variant<Char, Traits, Allocator>;
```
Defines the type stored into the variant.

## allocator_type
`public`
```cpp
using allocator_type = typename rebind_alloc_t<Allocator, value_type>;
```
Defines the allocator to use. Note that the classes `Allocator` gets rebound to match `value_type`.

## aliased_type
`public`
```cpp 
using aliased_type = std::vector<value_type, allocator_type>;
```
Represents the container used internally.

## size_type
`public`
```cpp 
using size_type = typename aliased_type::size_type;
```
Adopts the size type from aliased_type, usually `std::size_t`.

## difference_type
`public`
```cpp 
using difference_type = typename aliased_type::difference_type;
```
Adopts the difference type from aliased_type, usually `std::ptrdiff_t`.

## iterator
`public`
```cpp 
using iterator = typename aliased_type::iterator;
```
Adopts iterator from aliased_type.

## const_iterator
`public`
```cpp 
using const_iterator = typename aliased_type::const_iterator;
```
Adopts const_iterator from aliased_type.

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
basic_variant& operator<<(const T&);
```
Creates the input mapping for certain types to be recognized as variant.

**Parameters**
1) `const T&`\
Specifies the value to assign. Has to match [is_native_variant_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_input) requirements.

**Returns**
- `basic_variant&`\
The instance which was assigned to.

***

`public`
```c++
template<typename T, size_type N>
basic_variant& operator<<(const std::variant<T, N>&);
```
Creates the input mapping for `std::variant`. As `std::variant` is fairly different from other containers we avoid complicated concept magic and just provide an overload for it.

**Parameters**
1) `const std::variant<T, N>&`\
Specifies the value to assign. `T` Has to match [is_mapped_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_mapped_input) requirements.

**Returns**
- `basic_variant&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
template<typename T>
const basic_variant& operator>>(T&) const;
```
Creates the output mapping for certain types to be recognized as variant.

**Parameters**
1) `T&`\
Specifies the value to assign to. Has to match [is_native_variant_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_output) requirements.

**Returns**
- `const basic_variant&`\
The instance which was assigned from.

***

`public` `const`
```c++
template<typename T, size_type N>
const basic_variant& operator>>(std::variant<T, N>&) const;
```
Creates the output mapping for `std::variant`. As `std::variant` is fairly different from other containers we avoid complicated concept magic and just provide an overload for it.

**Parameters**
1) `std::variant<T, N>&`\
Specifies the value to assign to. `T` has to match [is_mapped_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_mapped_output) requirements.

**Returns**
- `const basic_variant&`\
The instance which was assigned from.

## operator[]
`public` `const`
```c++
const value_type& operator[](size_type) const;
```
Enables access to elements by index. 

**Parameters**
1) `size_type`\
Specifies the index of which value to access.

**Returns**
- `const value_type&`\
Reference to the value at the given index.

***

`public`
```c++
value_type& operator[](size_type);
```
Enables access to elements by index. 

**Parameters**
1) `size_type`\
Specifies the index of which value to access. Careful however, as indices greater than size will result in values to be inserted until the index provided is satisfied. Therefor calling this method providing the current size of the variant, results in 1 element to be added.

**Returns**
- `value_type&`\
Reference to the value at the given index.

## begin
`public` `const` `noexcept`
```c++
const_iterator begin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the variant.

***

`public` `noexcept`
```c++
iterator begin(void) noexcept;
```
Provides the begin iterator.

**Returns**
- `iterator`\
Iterator to the first element of the variant.

## cbegin
`public` `const` `noexcept`
```c++
const_iterator cbegin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the variant.

## cend
`public` `const` `noexcept`
```c++
const_iterator cend(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the variant.

## contains
`public` `const` `noexcept`
```c++
bool contains(size_type) const noexcept;
```
Determines whether an element at a given index exists.

**Parameters**
1) `size_type`\
The index to check for existence of an element.

**Returns**
- `bool`\
`true` if an element exists at the given index, `false` otherwise.

## end
`public` `const` `noexcept`
```c++
const_iterator end(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the variant.

***

`public` `noexcept`
```c++
iterator end(void) noexcept;
```
Provides the end iterator.

**Returns**
- `iterator`\
Iterator to the end of the variant.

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

## size
`public` `const` `noexcept`
```c++
size_type size(void) const noexcept;
```
Provides the variant's size.

**Returns**
- `size_type`\
The number of elements currently stored.