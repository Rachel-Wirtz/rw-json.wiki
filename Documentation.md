# rw::basic_json
```c++ 
template<typename Char, typename Traits = std::char_traits<Char>, typename Allocator = std::allocator<Char>>
struct basic_json;
```
`rw::basic_json` contains the entire library, all its functions and objects. Its template parameters define all sub types and are rebound to match each type's requirements (e.g. `rw::basic_json<Char, Traits, Allocator>::array` rebinds the Allocator to match it's value type).

#### Aliases:
```c++
using json    = basic_json<char>;
using wjson   = basic_json<wchar_t>;
using u8json  = basic_json<char8_t>;
using u16json = basic_json<char16_t>;
using u32json = basic_json<char32_t>;
```

**Constructors:**
```c++    
protected: basic_json()                  = default;
protected: basic_json(const basic_json&) = default;
protected: basic_json(basic_json&&)      = default;
```

**Destructor**:
```c++
protected: ~basic_json() = default;
```

**Members:**
```c++
template<typename From, typename To = variant>
static constexpr bool inputable;
```

**Methods:**
```c++

```

# rw::basic_json::variant