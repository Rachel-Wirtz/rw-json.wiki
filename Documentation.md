# rw::basic_json

Contains the entire library, all its functions and objects. Its template parameters define all sub types and are rebound to match each type's requirements (e.g. `rw::basic_json<Char, Traits, Allocator>::array` rebinds the Allocator to match it's value type).

## Declaration
```c++ 
template<typename Char, typename Traits = std::char_traits<Char>, typename Allocator = std::allocator<Char>>
struct basic_json;
```

## Aliases
```c++
using json    = basic_json<char>;
using wjson   = basic_json<wchar_t>;
using u8json  = basic_json<char8_t>;
using u16json = basic_json<char16_t>;
using u32json = basic_json<char32_t>;
```

## Members

### inputable
Concept to detect if a type `From` is mapped for input to the type `To`.
```c++
template<typename From, typename To = variant>
static constexpr bool inputable;
```

### outputable
Concept to detect if a type `To` is mapped for output from the type `From`.
```c++
template<typename To, typename From = variant>
static constexpr bool outputable;
```

### writable
Concept to detect if type `T` has known json grammar for writing. 
```c++
template<typename T>
static constexpr bool writable;
```

### readable
Concept to detect if type `T` has known json grammar for reading. 
```c++
template<typename T>
static constexpr bool readable;
```

## Methods

### basic_json()
The default constructor is protected and defaulted.
```c++    
protected: 
basic_json() = default;
```

### basic_json(const basic_json&)
The copy constructor is protected and defaulted.
```c++    
protected: 
basic_json(const basic_json&) = default;
```

### basic_json(basic_json&&)
The move constructor is protected and defaulted.
```c++    
protected: 
basic_json(basic_json&&) = default;
```

### ~basic_json()
The destructor is protected and defaulted.
```c++
protected: 
~basic_json() = default;
```

### operator=(const basic_json&)
The copy assignment operator is protected and defaulted.
```c++
protected: 
basic_json& operator=(const basic_json&) = default;
```

### operator=(basic_json&&)
The move assignment operator is protected and defaulted.
```c++
protected: 
basic_json& operator=(basic_json&&) = default;
```

### serialize(std::basic_ostream&, const T&, bool, int)
Serializes `value` which type has to either be `writable` or `inputable` into `os`. `use_indents` specifies if the output should be formatted and if so, `indent_level` specifies the initial indent to be used (1 indent = 1 tabulator). `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StreamTraits> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> serialize(std::basic_ostream<Char, StreamTraits>& os, const T& value, bool use_indents = false, int indent_level = 0) noexcept;
```

### serialize(std::basic_string&, const T&, bool, int)
Serializes `value` which type has to either be `writable` or `inputable` into `str`. `use_indents` specifies if the output should be formatted and if so, `indent_level` specifies the initial indent to be used (1 indent = 1 tabulator). `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StringTraits, typename StringAllocator> requires ((inputable<T, variant> || writable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> serialize(std::basic_string<Char, StringTraits, StringAllocator>& str, const T& value, bool use_indents = false, int indent_level = 0) noexcept;
```

### deserialize(std::basic_istream&, T&)
Deserializes from `is` into `value` which type has to either be `readable` or `outputable`. `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StreamTraits> requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> deserialize(std::basic_istream<Char, StreamTraits>& is, T& value) noexcept;
```

### deserialize(const std::basic_string&, T&)
Deserializes from `str` into `value` which type has to either be `readable` or `outputable`. `value` is required to not be a pointer type. Any exception thrown in the process is catched and returned as optional.
```c++
template<typename T, typename StringTraits, typename StringAllocator>  requires ((outputable<T, variant> || readable<T>) && !std::is_pointer_v<T>)
static std::optional<std::exception> deserialize(const std::basic_string<Char, StringTraits, StringAllocator>& str, T& value) noexcept;
```



# rw::basic_json::variant