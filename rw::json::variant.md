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

## null_type
`public`
```cpp
using null_type = basic_null<Char, Traits, Allocator>;
```
Defines the null type to use.

## string_type
`public`
```cpp
using string_type = basic_string<Char, Traits, Allocator>;
```
Defines the string type to use.

## number_type
`public`
```cpp
using number_type = basic_number<Char, Traits, Allocator>;
```
Defines the number type to use.

## array_type
`public`
```cpp
using array_type = basic_array<Char, Traits, Allocator>;
```
Defines the array type to use.

## object_type
`public`
```cpp
using object_type = basic_object<Char, Traits, Allocator>;
```
Defines the object type to use.

## boolean_type
`public`
```cpp
using boolean_type = basic_boolean<Char, Traits, Allocator>;
```
Defines the boolean type to use.

## aliased_type
`public`
```cpp 
using aliased_type = std::variant<null_type, string_type, number_type, array_type, object_type, boolean_type>;
```
Represents the type which is used internally.

# Members

## _Value
`private`
```c++
aliased_type _Value{ null_type{} };
```
Represents the stored value.

# Methods

## operator<<
`public`
```c++
template<typename T>
basic_variant& operator<<(const T&);
```
Creates the input mapping for certain types to be recognized as variant alternative.

**Parameters**
1) `const T&`\
Specifies the value to assign. Has to match [is_native_variant_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_input) requirements.

**Returns**
- `basic_variant&`\
The instance which was assigned to.

***

`public`
```c++
template<typename T, typename Deleter>
basic_variant& operator<<(const std::unique_ptr<T, Deleter>&);
```
Ensures an automatic mapping of any type against it's corresponding `std::unique_ptr`. If the pointer is `nullptr` the variant alternative `null_type` is set. Otherwise the pointer is dereferenced and passed to the mapping for `T`.

**Parameters**
1) `const std::unique_ptr<T, Deleter>&`\
Specifies the value to assign. `T` Has to match [is_native_variant_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_input) requirements.

**Returns**
- `basic_variant&`\
The instance which was assigned to.

***

`public`
```c++
template<typename T>
basic_variant& operator<<(const std::shared_ptr<T>&);
```
Ensures an automatic mapping of any type against it's corresponding `std::shared_ptr`. If the pointer is `nullptr` the variant alternative `null_type` is set. Otherwise the pointer is dereferenced and passed to the mapping for `T`.

**Parameters**
1) `const std::shared_ptr<T>&`\
Specifies the value to assign. `T` Has to match [is_native_variant_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_input) requirements.

**Returns**
- `basic_variant&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
template<typename T>
const basic_variant& operator>>(T&) const;
```
Creates the output mapping for certain types to be recognized as variant alternative.

**Parameters**
1) `T&`\
Specifies the value to assign. Has to match [is_native_variant_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_output) requirements.

**Returns**
- `const basic_variant&`\
The instance which was assigned from.

***

`public` `const`
```c++
template<typename T, typename Deleter>
const basic_variant& operator>>(std::unique_ptr<T, Deleter>&) const;
```
Ensures an automatic mapping of any type against it's corresponding `std::unique_ptr`. If the current variant alternative is `null_type`, the pointer is resetted to `nullptr`. Othewise, the pointer is initialized, if `nullptr`, dereferenced and passed over to the mapping for `T`.

**Parameters**
1) `std::unique_ptr<T, Deleter>&`\
Specifies the value to assign to. `T` Has to match [is_native_variant_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_output) requirements.

**Returns**
- `const basic_variant&`\
The instance which was assigned from.

***

`public` `const`
```c++
template<typename T>
const basic_variant& operator>>(std::shared_ptr<T>&) const;
```
Ensures an automatic mapping of any type against it's corresponding `std::shared_ptr`. If the current variant alternative is `null_type`, the pointer is resetted to `nullptr`. Othewise, the pointer is initialized, if `nullptr`, dereferenced and passed over to the mapping for `T`.

**Parameters**
1) `std::shared_ptr<T>&`\
Specifies the value to assign to. `T` Has to match [is_native_variant_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_output) requirements.

**Returns**
- `const basic_variant&`\
The instance which was assigned from.

## as
`public` `const`, `noexcept`
```c++
template<typename T>
const T& as(const T&) const noexcept;
```
Enables access to the variant alternative `T`. `T` has to match [is_variant_alternative](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_variant_alternative) requirements.

**Parameters**
1) `const T&`\
If the variant currently doesn't hold the alternative of type `T`, the reference provided here is returned.

**Returns**
- `const T&`\
Reference to the variant alternative `T`.

***

`public` `const`
```c++
template<typename T>
const T& as(void) const;
```
Enables access to the variant alternative `T`. `T` has to match [is_variant_alternative](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_variant_alternative) requirements.

**Returns**
- `const T&`\
Reference to the variant alternative `T`.

***

`public` `const`
```c++
template<typename T>
const basic_variant& operator>>(std::shared_ptr<T>&) const;
```
Ensures an automatic mapping of any type against it's corresponding `std::shared_ptr`. If the the current variant alternative is `null_type` the pointer is resetted. Otherwise the pointer is initialized, if `nullptr`, dereferenced and passed to the corresponding mapping for `T`.

**Parameters**
1) `std::shared_ptr<T>&`\
Specifies the value to assign to. `T` has to match is_native_variant_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_variant_output) requirements.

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