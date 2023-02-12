```c++
namespace rw;
```
My main namespace. Contains the json library.

# Types

## [basic_json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`struct`\
Encapsulates the json library.

## [json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`using`\
Aliases basic_json with `char` as character type, `std::char_traits<char>` as traits type and `std::allocator<char>` as allocator.

## [wjson](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`using`\
Aliases basic_json with `wchar_t` as character type, `std::char_traits<wchar_t>` as traits type and `std::allocator<wchar_t>` as allocator.

## [u8json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`using`\
Aliases basic_json with `char8_t` as character type, `std::char_traits<char8_t>` as traits type and `std::allocator<char8_t>` as allocator.

## [u16json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`using`\
Aliases basic_json with `char16_t` as character type, `std::char_traits<char16_t>` as traits type and `std::allocator<char16_t>` as allocator.

## [u32json](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json)
`using`\
Aliases basic_json with `char32_t` as character type, `std::char_traits<char32_t>` as traits type and `std::allocator<char32_t>` as allocator.