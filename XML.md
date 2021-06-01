**Note: The documentation has moved to the [LuaWebGen website](http://luawebgen.refreezed.com/docs/).**
**Information here may be out of date!**



<small>[v1.2]</small>
The XML module, available through the `xml` global, handles XML data parsing and contains XML and HTML related functionality.

> **Note:** The API is very similar to [Penlight's](https://lunarmodules.github.io/Penlight/manual/06-data.md.html#XML).
> Most functions have new names, but the Penlight names also work.

- [Introduction](#introduction)
	- [Elements](#elements)
	- [Example](#example)
- [Functions](#functions)

---



## Introduction

Accessing XML data through the [data](Objects#data) object (or calling [xml.parseXml()](#parsexml)) will get you an XML *node* back (or specifically, an *element*).
A node can be two things: XML tags become *elements* (represented by tables) while all other data become *text nodes* (represented by strings).

Elements are sometimes also called *documents* in this documentation and other places, especially when referring to the root element in a node tree.


### Elements

Elements always have a `tag` field and an `attr` field (for attributes).
They are also arrays containing child nodes.

```lua
element = {
	tag  = tagName,
	attr = {
		[name1]=value1, [name2]=value2, ...
	},
	[1]=childNode1, [2]=childNode2, ...
}
```

> A similar format is used in other libraries too.
> [LuaExpat](http://matthewwild.co.uk/projects/luaexpat/index.html) calls it [LOM](http://matthewwild.co.uk/projects/luaexpat/lom.html).


### Example

The following XML...

```xml
<animal type="dog" name="Puddles">
	<hobbies>Biting &amp; eating</hobbies>
	<!-- Comments are ignored. -->
	How did this <![CDATA[ get here? ]]>
</animal>
```

...results in this table:

```lua
document = {
	tag  = "animal",
	attr = {
		["name"] = "Puddles",
		["type"] = "dog",
	},
	[1] = "\n\t",
	[2] = {
		tag  = "hobbies",
		attr = {},
		[1]  = "Biting & eating",
	},
	[3] = "\n\t\n\tHow did this  get here? \n",
}
```

Notice how all whitespace is preserved, and that CDATA sections become text.



## Functions

Note: All functions can be called as methods on elements (i.e. `xml.toXml(element)` is the same as `element:toXml()`).

- [addChild](#addchild)
- [clone](#clone)
- [compare](#compare)
- [contentsToHtml](#contentstohtml)
- [contentsToXml](#contentstoxml)
- [eachChild](#eachchild)
- [eachChildElement](#eachchildelement)
- [eachMatchingChildElement](#eachmatchingchildelement)
- [element](#element)
- [encodeMoreEntities](#encodemoreentities)
- [encodeRequiredEntities](#encoderequiredentities)
- [filter](#filter)
- [findAllElementsByName](#findallelementsbyname)
- [getAttributes](#getattributes)
- [getChildByName](#getchildbyname)
- [getFirstElement](#getfirstelement)
- [getHtmlText](#gethtmltext)
- [getText](#gettext)
- [getTextOfDirectChildren](#gettextofchildren)
- [isElement](#iselement)
- [isText](#istext)
- [makeElementConstructors](#makeelementconstructors)
- [mapElements](#mapelements)
- [match](#match)
- [newElement](#newelement)
- [parseHtml](#parsehtml)
- [parseXml](#parsexml)
- [removeWhitespaceNodes](#removewhitespacenodes)
- [setAttribute](#setattribute)
- [substitute](#substitute)
- [toHtml](#tohtml)
- [toPrettyXml](#toprettyxml)
- [toXml](#toxml)
- [updateAttributes](#updateattributes)
- [walk](#walk)


### addChild

`xml.addChild( element, childNode )`

Add a child node to an element.

> Penlight alias: `Element:add_direct_child()`


### clone

`nodeClone = xml.clone( node [, textSubstitutionCallback ] )`

Clones a node and it's children.
If the `textSubstitutionCallback` arguments is given, it should be a function with this signature:

`text = textSubstitutionCallback( text, kind, parentElement )`

This function is called for every text node, tag name and attribute in the node tree.
It can modify the values of these things for the clone by returning a modified string.
`kind` will be `"*TEXT"` for text nodes, `"*TAG"` for tag names, and the attribute name for attributes.
`parentElement` will be **nil** if the initial `node` argument is a text node.


### compare

`nodesLookEqual = xml.compare( value1, value2 )`

Returns **true** if the values are two nodes that look equal, **false** otherwise.
Returns **false** if any value is not a node.


### contentsToHtml

`htmlString = xml.contentsToHtml( node )`

<small>[v1.3]</small>
Convert the child nodes of a node into an HTML string.

Also see [xml.toHtml()](#tohtml).


### contentsToXml

`xmlString = xml.contentsToXml( node )`

<small>[v1.3]</small>
Convert the child nodes of a node into an XML string.

Also see [xml.toXml()](#toxml).


### eachChild

`for childNode in xml.eachChild( element )`

Iterate over child nodes.

> Penlight alias: `Element:children()`


### eachChildElement

`for childElement in xml.eachChildElement( element )`

Iterate over child elements (skipping over text nodes).

> Penlight alias: `Element:childtags()`


### eachMatchingChildElement

`for childElement in xml.eachMatchingChildElement( element, tag )`

Iterate over child elements that have the given tag name.

<!-- > Penlight alias: `Element:matching_tags()` -->


### element

`element = xml.element( tag [, childNode ] )`<br>
`element = xml.element( tag, attributesAndChildNodes )`

Convenient function for creating a new element.
The second argument, if given, can be either a node to put in the element as it's first child, or a combination of an array of child elements and a table of attributes.
Examples:

```lua
local person = xml.element("person")
local month  = xml.element("month", "April")
local planet = xml.element("planet", xml.element("moon"))

local chicken = xml.element("chicken", {
	age = "3",
	id  = "942-8483",

	xml.element("egg"),
	xml.element("egg"),
})
```

Also see [xml.newElement()](#newelement).

> Penlight alias: `xml.elem()`


### encodeRequiredEntities

`encodedString = xml.encodeRequiredEntities( string )`

<small>[v1.3]</small>
Encode `&`, `<`, `>`, `"` and `'` characters into XML/HTML entities (`&amp;` etc.).
This is the same function as [entities()](Functions#entities).


### encodeMoreEntities

`html = xml.encodeMoreEntities( string )`

<small>[v1.3]</small>
Encode `&`, `<`, `>`, `"` and `'` characters into HTML entities (`&amp;` etc.).
Also encodes some additional spaces and invisible characters, like `&nbsp;` and `&InvisibleTimes;`.


### filter

`xml.filter( element [, textSubstitutionCallback ] )`

Clone an element and it's children.
This is an alias for [xml.clone()](#clone).


### findAllElementsByName

`elements = xml.findAllElementsByName( element, tag [, doNotRecurse=false ] )`

Get all child elements that have the given tag, optionally non-recursively.

> Penlight alias: `Element:get_elements_with_name()`


### getAttributes

`attributes = xml.getAttributes( element )`

Get the attributes table for an element (i.e. `element.attr`).
Note that the actual table is returned - not a copy of it!

Note: You can use [xml.setAttribute()](#setattribute) or [xml.updateAttributes()](#updateattributes) for updating attributes.

> Penlight alias: `Element:get_attribs()`


### getChildByName

`childElement = xml.getChildByName( element, tag )`

Get the first child element with a given tag name.
Returns **nil** if none exist.

> Penlight alias: `Element:child_with_name()`


### getFirstElement

`childElement = xml.getFirstElement( element )`

Get the first child element.
Returns **nil** if none exist.

> Penlight alias: `Element:first_childtag()`


### getHtmlText

`text = xml.getHtmlText( element )`

<small>[v1.3]</small>
Get the full text value of an element (i.e. the concatenation of all child text nodes, recursively).
Unlike [xml.getText()](#gettext), this function is aware of HTML-specific properties, e.g. that the `alt` attribute of `<img>` tags can be used as a textual replacement for the image.


### getText

`text = xml.getText( element )`

Get the full text value of an element (i.e. the concatenation of all child text nodes, recursively).

Also see [xml.getHtmlText()](#gethtmltext).


### getTextOfDirectChildren

`text = xml.getTextOfDirectChildren( element )`

Get the full text value of an element's direct children (i.e. the concatenation of all child text nodes, non-recursively).

(In most cases you probably want to use [xml.getText()](#gettext) or [xml.getHtmlText()](#gethtmltext) instead of this function.)

> Penlight alias: `Element:get_text()`


### isElement

`bool = xml.isElement( value )`

Check if a value is an element.

> Penlight alias: `xml.is_tag()`


### isText

`bool = xml.isText( value )`

Check if a value is a text node.
(Any string value will make the function return **true**.)


### makeElementConstructors

`constructor1, constructor2, ... = xml.makeElementConstructors( tags )`<br>
`constructor1, constructor2, ... = xml.makeElementConstructors "tag1,tag2,..."`

Given a list of tag names, return a number of element constructors.
The argument can either be an array of tag names, or a string with comma-separated tags.

A constructor creates a new element with the respective tag name every time it's called.
It's a function with this signature:

`element = constructor( [ childNode ] )`<br>
`element = constructor( attributesAndChildNodes )`

The argument, if given, can be either a node to put in the element as it's first child, or a combination of an array of child elements and a table of attributes
(same as the argument for [xml.element()](#element)).

Example:

```lua
local bowl,fruit = xml.makeElementConstructors "bowl,fruit"
local document   = bowl{ size="small", fruit"Apple", fruit"Orange" }
print(document) -- <bowl size="small"><fruit>Apple</fruit><fruit>Orange</fruit></bowl>
```

> Penlight alias: `xml.tags()`


### mapElements

`element         = xml.mapElements( element, callback )`<br>
`replacementNode = callback( childElement )`

Visit and call a function on all child elements of an element (non-recursively), possibility modifying the document.
Returning a node from the callback replaces the current element, while returning **nil** removes it.

> Penlight alias: `Element:maptags()`


### match

`matches = xml.match( document, xmlStringPattern )`<br>
`matches = xml.match( document, elementPattern )`

Find things in a document by supplying a pattern.
This is the opposite function of [xml.substitute()](#substitute).
See the [Penlight manual](https://lunarmodules.github.io/Penlight/manual/06-data.md.html#XML) on the subject for more info (look for the sections describing templates).
Returns **nil** and a message on error.


### newElement

`element = xml.newElement( tag [, attributes ] )`

Create a new element, optionally initialized with a given attributes table.
Examples:

```lua
local person  = xml.newElement("person")
local chicken = xml.newElement("chicken", {age="3", id="942-8483"})
```

Also see [xml.element()](element).

> Penlight alias: `xml.new()`


### parseHtml

`element = xml.parseHtml( xmlString [, filePathForErrorMessages ] )`

Parse a string containing HTML markup.
Returns **nil** and a message on error.
Example:

```lua
local document = xml.parseHtml("<!DOCTYPE html>\n<html><head><script> var result = 1 & 3; </script></head></html>")
print(document[1][1].tag) -- script
```


### parseXml

`element = xml.parseXml( xmlString [, filePathForErrorMessages ] )`

Parse a string containing XML markup.
Returns **nil** and a message on error.
Example:

```lua
local document = xml.parseXml("<foo><bar/></foo>")
print(document[1].tag) -- bar
```


### removeWhitespaceNodes

`xml.removeWhitespaceNodes( document )`

Recursively remove all text nodes that don't contain any non-whitespace characters from the document.

```lua
print(document:toXml())
--[[ Output:
<horses>
	<horse>
		<name> Glitter </name>
	</horse>
	<horse>
		<name>Rush  </name>
	</horse>
</horses>
]]

document:removeWhitespaceNodes()
print(document:toXml())
--[[ Output:
<horses><horse><name> Glitter </name></horse><horse><name>Rush  </name></horse></horses>
]]
```


### setAttribute

`xml.setAttribute( element, attributeName, attributeValue )`<br>
`xml.setAttribute( element, attributeName, nil )`

Add a new attribute, or update the value of an existing.
Specify a **nil** value to remove the attribute.

> Penlight alias: `Element:set_attrib()`


### substitute

`newDocument = xml.substitute( xmlString, data )`<br>
`newDocument = xml.substitute( document,  data )`

Create a substituted copy of a document.
This is the opposite function of [xml.match()](#match).
See the [Penlight manual](https://lunarmodules.github.io/Penlight/manual/06-data.md.html#XML) on the subject for more info (look for the sections describing templates).
Returns **nil** and a message on error.

> Penlight alias: `Element:subst()`


### toHtml

`htmlString = xml.toHtml( node [, preface=false ] )`

Convert a node into an HTML string.

`preface`, if given, can either be a boolean that says whether a standard `<!DOCTYPE html>` string should be prepended, or be a string containing the given preface that should be added.
Example:

```lua
local document = xml.parseHtml('<html  x = "y"  ><body><input type=text disabled></body></html>')

print(document:toHtml())
--[[ Output:
<html x="y"><body><input type="text" disabled></body></html>
]]
```


### toPrettyXml

`xmlString = xml.toPrettyXml( node [, initIndent="", indent=noIndent, attrIndent=noIndent, preface=false ] )`

Convert a node into an XML string with some "pretty" modifications.

(Generally, you probably want to use [xml.toXml()](#toxml) instead of this function.)

`initIndent` will be prepended to each line.
Specifying `indent` puts each tag on a new line.
Specifying `attrIndent` puts each attribute on a new line.
`preface`, if given, can either be a boolean that says whether a standard `<?xml...?>` string should be prepended, or be a string containing the given preface that should be added.
Examples:

```lua
local document = xml.parseXml('<foo x="y"><bar/></foo>')

print(document:toPrettyXml("", "  "))
--[[ Output:
<foo x="y">
  <bar/>
</foo>
]]

print(document:toPrettyXml("", "    ", "  ", '<?xml version="1.0"?>'))
--[[ Output:
<?xml version="1.0"?>
<foo
  x="y"
>
    <bar/>
</foo>
]]
```

This function is used when calling `tostring(element)`.
Also see [xml.toXml()](#toxml).

> Penlight alias: `xml.tostring()`


### toXml

`xmlString = xml.toXml( node [, preface=false ] )`

Convert a node into an XML string.

`preface`, if given, can either be a boolean that says whether a standard `<?xml...?>` string should be prepended, or be a string containing the given preface that should be added.
Examples:

```lua
local document = xml.parseXml('<foo  x = "y"  ><bar /></foo>')

print(document:toXml())
--[[ Output:
<foo x="y"><bar/></foo>
]]

print(document:toXml('<?xml version="1.0"?>'))
--[[ Output:
<?xml version="1.0"?>
<foo x="y"><bar/></foo>
]]
```

Also see [xml.toPrettyXml()](#toprettyxml).


### updateAttributes

`xml.updateAttributes( element, attributes )`

Add new attributes, or update the values of existing.

> Penlight alias: `Element:set_attribs()`


### walk

`xml.walk( document, depthFirst, callback )`<br>
`traversalAction = callback( tag, element )`<br>
`traversalAction = "stop"|"ignorechildren"|nil`

Have a function recursively be called on every element in a document (including itself and excluding text nodes).
If `depthFirst` is **true** then child elements are visited before parent elements.

Return `"stop"` from the callback to stop the traversal completely,
return `"ignorechildren"` to make the traversal skip all children (unless `depthFirst` is **true** in which case it does nothing),
or return **nil** (or nothing) to continue the traversal.

Example:

```lua
document:walk(false, function(tag, el)
	if tag == "dog" then
		local dogName = (el.attr.name or "something")
		printf("Found doggo called %s!", dogName)
	end
end)
```


