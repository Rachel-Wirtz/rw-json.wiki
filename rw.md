My main namespace. Contains the json library.
```c++
namespace rw;
```

# Types

## [basic_json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Encapsulated the json library.
```c++
template<typename Char, typename Traits = std::char_traits<Char>, typename Allocator = std::allocator<Char>>
struct basic_json;
```

# Aliases

## [json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Aliases basic_json with `char` as character type, `std::char_traits<char>` as traits type and `std::allocator<char>` as allocator.
```c++
using json = basic_json<char>;
```

## [wjson](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Aliases basic_json with `wchar_t` as character type, `std::char_traits<wchar_t>` as traits type and `std::allocator<wchar_t>` as allocator.
```c++
using wjson = basic_json<wchar_t>;
```

## [u8json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Aliases basic_json with `char8_t` as character type, `std::char_traits<char8_t>` as traits type and `std::allocator<char8_t>` as allocator.
```c++
using u8json  = basic_json<char8_t>;
```

## [u16json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Aliases basic_json with `char16_t` as character type, `std::char_traits<char16_t>` as traits type and `std::allocator<char16_t>` as allocator.
```c++
using u16json = basic_json<char16_t>;
```

## [u32json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
Aliases basic_json with `char32_t` as character type, `std::char_traits<char32_t>` as traits type and `std::allocator<char32_t>` as allocator.
```c++
using u32json = basic_json<char32_t>;
```