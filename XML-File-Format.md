# Elements

* [Structure elements](#structure-elements): [\<lib\>](#lib)
* [Object description elements](#object-description-elements): [\<struct\>](#struct), [\<object\>](#object), [\<def\>](#def)
* [Function elements](#function-elements): [\<function\>](#function), [\<method\>](#method), [\<ctor\>](#ctor), [\<dtor\>](#dtor), [\<ref\>](#ref), [\<unref\>](#unref)
* [Attributes and properties elements](#attribute-and-properties-elements): [\<prop\>](#prop), [\<field\>](#field)
* [Misc elements](#misc-elements): [\<constant\>](#constant)

## Structure elements
### \<lib\>
The `lib` element defines an [Ender Library](https://turran.github.io/ender/docs/group__Ender__Lib__Group.html). That is, the C library you want to describe.

*Content:* [\<struct\>](#struct), [\<object\>](#object), [\<constant\>](#constant), [\<def\>](#def), [\<function\>](#function), [\<method\>](#method)

*Attributes:*
* __name__: The name of the library, so for a libenesim.so, use just `enesim`
* __version__: The version of the library, for a libenesim-1.so, use `1`
* __case__: What case was the library using. Possible values are: `underscore` for symbols like `foo_bar_get`, `camelcase` for symbols like `fooBarGet`, and `pascal` for symbols like `FooBarGet`

*Example:*
```xml
<?xml version="1.0" standalone="yes"?>
<lib name="foo" version="0" case="underscore"/>
```
The above XML will use the library libenesim-0.so.

## Object description elements

### \<object\>
The `object` element defines an [Ender Object](https://turran.github.io/ender/docs/group__Ender__Object__Group.html).

*Content:* [\<prop\>](#prop), [\<function\>](#function), [\<method\>](#method), [\<ctor\>](#ctor), [\<dtor\>](#dtor), [\<ref\>](#ref), [\<unref\>](#unref)

*Attributes:*

*Example:*
### \<struct\>
The `struct` element defines an [Ender Struct](https://turran.github.io/ender/docs/group__Ender__Struct__Group.html). 

*Content:* [\<field\>](#field), [\<function\>](#function), [\<method\>](#method)

*Attributes:*

*Example:*


### \<def\>
The `struct` element defines an [Ender Def](https://turran.github.io/ender/docs/group__Ender__Def__Group.html). 

*Content:*

*Attributes:*

*Example:*

## Function elements

### \<method\>
The `method` element defines an [Ender Function](https://turran.github.io/ender/docs/group__Ender__Function__Group.html) that works for a particular instance of a [\<struct\>](#struct), [\<object\>](#object) or [\<def\>](#def)

*Content:* [\<return\>](#return), [\<arg\>](#arg)

*Attributes:*
*Example:*

### \<function\>
The `function` element defines an [Ender Function](https://turran.github.io/ender/docs/group__Ender__Function__Group.html).

*Content:* [\<return\>](#return), [\<arg\>](#arg)

*Attributes:*

*Example:*

### \<ctor\>
*Content:*

*Attributes:*

*Example:*
### \<dtor\>
*Content:*

*Attributes:*

*Example:*
### \<ref\>
*Content:*

*Attributes:*

*Example:*
### \<unref\>
*Content:*

*Attributes:*

*Example:*


## Attributes and properties elements
### \<prop\>
*Content:*

*Attributes:*

*Example:*

### \<field\>
*Content:*

*Attributes:*

*Example:*


### \<constant\>
*Content:*

*Attributes:*

*Example:*



```xml
<?xml version="1.0" standalone="yes"?>
<lib name="foo" version="0" case="underscore">
  <!-- Define the struct -->
  <struct name="foo.s1">
    <!-- Now the fields -->
    <field name="i" type="i32"/>
    <field name="s" type="string"/>
    <!-- A method always receives the struct/object as its first argument -->
    <method name="has_i">
      <return type="i32" transfer="full"/>
    </mthod>
  </struct>
</lib>
```
