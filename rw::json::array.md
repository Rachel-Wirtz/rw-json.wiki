```c++
template<
    typename Char, 
    typename Traits = std::char_traits<Char>, 
    typename Allocator = std::allocator<Char>
>
class basic_array;
```
Defines the array value type.

# Template Arguments

## Char
Defines which character type to use.

## Traits
Defines which character traits to use. Defaults to `std::char_traits<Char>`.

## Allocator
Defines which allocator to use. Defaults to `std::allocator<Char>`.

# Aliases

## value_type
```cpp
using value_type = basic_variant<Char, Traits, Allocator>;
```
Defines the type stored into the array.

## allocator_type
```cpp
using allocator_type = typename detail::rebind_alloc_t<Allocator, value_type>;
```
Defines the allocator to use. Note that the classes `Allocator` gets rebound to match `value_type`.

## aliased_type
```cpp 
using aliased_type = std::vector<value_type, allocator_type>;
```
Represents the container used internally.

## size_type
```cpp 
using size_type = typename aliased_type::size_type;
```
Adopts the size type from aliased_type, usually `std::size_t`.

## difference_type
```cpp 
using difference_type = typename aliased_type::difference_type;
```
Adopts the difference type from aliased_type, usually `std::ptrdiff_t`.

## iterator
```cpp 
using iterator = typename aliased_type::iterator;
```
Adopts iterator from aliased_type.

## const_iterator
```cpp 
using const_iterator = typename aliased_type::const_iterator;
```
Adopts const_iterator from aliased_type.

# Methods

## operator<<
```c++
template<typename T>
basic_array& operator<<(const T&);
```
Creates the input mapping for certain types to be recognized as array.

**Parameters**
1) `const T&`\
Specifies the value to assign. Has to match [is_default_array_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_default_array_input) requirements.

**Returns**
- `basic_array&`\
The instance which was assigned to.

***

```c++
template<typename T, size_type N>
basic_array& operator<<(const std::array<T, N>&);
```
Creates the input mapping for `std::array`. As `std::array` is fairly different from other containers we avoid complicated concept magic and just provide an overload for it.

**Parameters**
1) `const std::array<T, N>&`\
Specifies the value to assign. `T` Has to match [is_user_input](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_user_input) requirements.

**Returns**
- `basic_array&`\
The instance which was assigned to.

## operator>>
```c++
template<typename T>
const basic_array& operator>>(T&) const;
```
Creates the output mapping for certain types to be recognized as array.

**Parameters**
1) `T&`\
Specifies the value to assign to. Has to match [is_default_array_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_default_array_output) requirements.

**Returns**
- `const basic_array&`\
The instance which was assigned from.

***

```c++
template<typename T, size_type N>
const basic_array& operator>>(std::array<T, N>&) const;
```
Creates the output mapping for `std::array`. As `std::array` is fairly different from other containers we avoid complicated concept magic and just provide an overload for it.

**Parameters**
1) `std::array<T, N>&`\
Specifies the value to assign to. `T` has to match [is_user_output](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::json#is_user_output) requirements.

**Returns**
- `const basic_array&`\
The instance which was assigned from.

## operator[]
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

```c++
value_type& operator[](size_type);
```
Enables access to elements by index. 

**Parameters**
1) `size_type`\
Specifies the index of which value to access. Careful however, as indices greater than size will result in values to be inserted until the index provided is satisfied. Therefor calling this method providing the current size of the array, results in 1 element to be added.

**Returns**
- `value_type&`\
Reference to the value at the given index.

## begin
```c++
const_iterator begin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the array.

***

```c++
iterator begin(void) noexcept;
```
Provides the begin iterator.

**Returns**
- `iterator`\
Iterator to the first element of the array.

## cbegin
```c++
const_iterator cbegin(void) const noexcept;
```
Provides the begin iterator.

**Returns**
- `const_iterator`\
Iterator to the first element of the array.

## cend
```c++
const_iterator cend(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the array.

## contains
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
```c++
const_iterator end(void) const noexcept;
```
Provides the end iterator.

**Returns**
- `const_iterator`\
Iterator for the end of the array.

***

```c++
iterator end(void) noexcept;
```
Provides the end iterator.

**Returns**
- `iterator`\
Iterator to the end of the array.

## get
```c++
const aliased_type& get(void) const noexcept;
```
Enables access to the stored value.

**Returns**
- `const aliased_type&`\
Reference to the value stored.

***
```c++
aliased_type& get(void) noexcept;
```
Enables access to the stored value.

**Returns**
- `aliased_type&`\
Reference to the value stored.

## size
```c++
size_type size(void) const noexcept;
```
Provides the array's size.

**Returns**
- `size_type`\
The number of elements currently stored.