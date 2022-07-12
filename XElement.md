# XElement Class

An XML element

## Static Methods

### parse(text: String): XElement

Load an XElement from it's string representation.

### new(name: String, args: XElement|XAttribute|Sequence ...)

Create an new element with the given contents. Due to the 16 parameter limit you can have up to 15 content items using this function signature. But you can also just pass a Sequence of content items which can of course be any length. Given no content items, you will have an empty element.

## Methods

### toString: String

Gets the string representation ofbthe element.

### write(writerCallable: Fn\<String\>)

Provide a writer function, for example, to write directly to a file stream.

### name: String

The name of the element

### value: String

Gets the string value of the element. This is only relevant it there is no content elements.

### value=(v: Object)

Sets the string value of the element to `v.toString`. This is only relevant it there is no content elements.

### attributes: Sequence\<XAttribute\>

All attributes of the element. An empty sequence if there are none.

### attribute(name: String): XAttribute

The attribute of the given name, or null if one of this name is not found.

### elements: Sequence\<XElement\>

All child elements of the element.

### element(name: String): XElement

Gets the first child element with the given name, or null if none are found.

### elements(name: String): Sequence\<XElement\>

Gets all elements of the given name. An empty sequence if none are found.

### child(name: String): XAttribute|XElement

Gets the first child element or attribute of the given name. Attributes get priority.

### add(child: XAttribute|XElement|Sequence)

Adds the child attribute or element to this element, or adds all items of the sequence as children.

### remove(child: XAttribute|XElement)

Removes the child attribute or element from this element.

### setAttributeValue(name: String, value: Object)

Set the value of the attribute of the given name. Creates new attribute if it doesn't already exist. The value is set to `value.toString`. Setting value to null will remove the attribute.
