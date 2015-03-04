## Elements
### lib
The `lib` element defines a [library](https://turran.github.io/ender/docs/group__Ender__Lib__Group.html)

*Content:*
* [struct](#struct)
* [object](#object)
* [constant](#constant)
* [def](#def)
* [function](#function)

*Attributes:*
* name
* version
* case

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