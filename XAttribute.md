# XAttribute Class

An XML attribute

## Static Methods

### parse(text: String): XAttribute

Load an attribute from it's string representation. 

```
var attrString = "name=\"value\""
var attributeObj = XAttribute.parse(attrString)
```

### new(name: String, value: Object): XAttribute

Constructor to create a new attribute. The value can be anything any object, and the value stored in the attibute will be `value.toString`

## Methods

### name: String

The name of the attribute

### value: String

The value of the attribute

### value=(v: Object)

Set the value of the attribute. Any Object is accepted, and the stored value will be `v.toString`

### toString: String

The string representation of the attribute.

### write(writerCallable: Fn\<String\>)

Hook for a custom write function so you can, for example, write the attribute directly to a file stream.
