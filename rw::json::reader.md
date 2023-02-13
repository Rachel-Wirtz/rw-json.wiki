```c++
struct reader;
```
Defines the deserialization grammar for all value types.

# Methods

## operator()
`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, null&) const;
```
Reads a null value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `null&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, string&) const;
```
Reads a string value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `string&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, number&) const;
```
Reads a number value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `number&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, array&) const;
```
Reads a array value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `array&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, object&) const;
```
Reads a object value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `object&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, boolean&) const;
```
Reads a boolean value from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `boolean&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.

***

`public` `const`
```c++
std::basic_istream& operator()(std::basic_istream&, variant&) const;
```
Reads a variantvalue from a stream.

**Parameters**
1) `std::basic_istream&`\
Specifies the stream from which to read from. The stream's character type needs to match the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

2) `variant&`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.


## get_char
`private` `static` `constexpr` `noexcept`
```c++
static constexpr const Char get_char(const Head&, const Tail& ... ) noexcept;
```
Select a character based on the [Char](https://github.com/Rachel-Wirtz/rw-json/wiki/rw::basic_json#template-parameters) template parameter.

**Parameters**
1) `const Head&`\


2) `const Tail& ...`\
Specifies the output value.

**Returns**
- `std::basic_istream&`\
The stream provided in parameter 1.