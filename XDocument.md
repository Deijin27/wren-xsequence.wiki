# XDocument Class

An xml document, which contains a single "root" element.

## Static Methods

### parse(text: String): XDocument

Load an XDocument from it's string representation.

```
var docString = """
<?xml version="1.0" encoding="utf-8"?>
<fishies amount="2">
  <danio name="zebra" color="red"/>
  <danio name="pearl" color="pink"/>
  <danio>value</danio>
</fishies>
```

### new(): XDocument

Create an empty document.

### new(rootElement: XElement): XDocument

Create a new xml document with given root element

## Methods

### toString: String

Gets the string representation of the document

### write(writerCallable: Fn\<String\>)

Write the document with a custom writer function, for example, directly to a file stream.

### root: XElement

The root element of the document

### root=(element: XElement)

Set the root element of the document