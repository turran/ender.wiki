## Elements
### lib
The `lib` element defines a [library](https://turran.github.io/ender/docs/group__Ender__Lib__Group.html). That is, the C library you want to describe.

*Content:*
* [struct](#struct)
* [object](#object)
* [constant](#constant)
* [def](#def)
* [function](#function)

*Attributes:*
* __name__: The name of the library, so for a libenesim.so, use just `enesim`
* __version__: The version of the library, for a libenesim-1.so, use `1`
* __case__: What case was the library using. Possible values are: `underscore` for symbols like `foo_bar_get`, `camelcase` for symbols like `fooBarGet`, and `pascal` for symbols like `FooBarGet`

*Example:*
```xml
<?xml version="1.0" standalone="yes"?>
<lib name="foo" version="0" case="underscore">
```
The above XML will use the library libenesim-0.so.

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

### object
### struct
### method
### function
### ctor
### dtor
### ref
### unref
### prop
### constant
### def