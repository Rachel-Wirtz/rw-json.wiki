```c++
template<typename Char, typename Traits, typename Allocator>
class basic_object;

using object    = basic_object<char>;
using wobject   = basic_object<wchar_t>;
using u8object  = basic_object<char8_t>;
using u16object = basic_object<char16_t>;
using u32object = basic_object<char32_t>;
```
Defines the object value type.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Aliases

## key_type
`public`
```cpp
using key_type = std::basic_string<Char, Traits, Allocator>;
```
Defines the key type to be used.

## mapped_type
`public`
```cpp
using mapped_type = basic_variant<Char, Traits, Allocator>;
```
Defines the type stored into the object.

## hasher
`public`
```cpp
using hasher = std::hash<key_type>;
```
Defines which has function to use for the keys.

## key_equal
```cpp
using key_equal = std::equal_to<key_type>;
```
Defines which comparison function to use for the keys.

## allocator_type
`public`
```cpp
using allocator_type = typename rebind_alloc_t<Allocator, std::pair<const key_type, mapped_type>>;
```
Defines the allocator to use. Note that the classes `Allocator` gets rebound to match `std::pair<const key_type, mapped_type>`.

## aliased_type
`public`
```cpp 
using aliased_type = std::unordered_map<key_type, mapped_type, hasher, key_equal, allocator_type>;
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
basic_object& operator<<(const T&);
```
Creates the input mapping for certain types to be recognized as object.

**Parameters**
1) `const T&`\
Specifies the value to assign. Has to match [is_native_object_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_object_input) requirements.

**Returns**
- `basic_object&`\
The instance which was assigned to.

## operator>>
`public` `const`
```c++
template<typename T>
const basic_object& operator>>(T&) const;
```
Creates the output mapping for certain types to be recognized as object.

**Parameters**
1) `T&`\
Specifies the value to assign to. Has to match [is_native_object_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_native_object_output) requirements.

**Returns**
- `const basic_object&`\
The instance which was assigned from.

## operator[]
`public` `const`
```c++
const mapped_type& operator[](const key_type&) const;
```
Enables access to elements by key. 

**Parameters**
1) `const key_type&`\
Specifies the key of which value to access.

**Returns**
- `const mapped_type&`\
Reference to the value at the given index.

***

`public`
```c++
mapped_type& operator[](const key_type&);
```
Enables access to elements by key. 

**Parameters**
1) `const key_type&`\
Specifies the key of which value to access. If a value with given key does not exist it is automatically inserted.

**Returns**
- `mapped_type&`\
Reference to the value at the given key.

***

`public`
```c++
mapped_type& operator[](key_type&&);
```
Enables access to elements by key. 

**Parameters**
1) `key_type&&`\
Specifies the key of which value to access. If a value with given key does not exist it is automatically inserted.

**Returns**
- `mapped_type&`\
Reference to the value at the given key.

## begin
`public` `const` `noexcept`
```c++
const_iterator begin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the object.

***

`public` `noexcept`
```c++
iterator begin(void) noexcept;
```
Provides the begin iterator.

**Returns**
- `iterator`\
Iterator to the first element of the object.

## cbegin
`public` `const` `noexcept`
```c++
const_iterator cbegin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the object.

## cend
`public` `const` `noexcept`
```c++
const_iterator cend(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the object.

## contains
`public` `const` `noexcept`
```c++
bool contains(const key_type&) const noexcept;
```
Determines whether an element with given key exists.

**Parameters**
1) `const key_type&`\
The key to check for existence of an element.

**Returns**
- `bool`\
`true` if an element exists with the given key, `false` otherwise.

## end
`public` `const` `noexcept`
```c++
const_iterator end(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the object.

***

`public` `noexcept`
```c++
iterator end(void) noexcept;
```
Provides the end iterator.

**Returns**
- `iterator`\
Iterator to the end of the object.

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
Provides the object's size.

**Returns**
- `size_type`\
The number of elements currently stored.