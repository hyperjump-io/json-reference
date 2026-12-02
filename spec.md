# JSON Reference (JRef) Media Type Specification

## Introduction

JSON Reference (JRef) is an extension of the [JSON] data interchange format.
JRef extends [JSON] to add a "reference" type. The spirit of this specification
is to continue the work started by the [JSON Reference I-D]. A document written
for those drafts is almost always a JRef document that means the same thing.
This specification defines things in a different way, uses [URL]s rather than
URIs, and assigns a media type identifier.

## Media Type

The JRef media type is identified as `application/reference+json` and uses the
`jref` file extension.

### Fragments

A [URL fragment] that is empty or starts with a `/` MUST be interpreted as a
[JSON Pointer], after it's percent-decoded. The secondary resource identified
by a [JSON Pointer] fragment is the JRef value obtained by applying the [JSON
Pointer] to the full JRef document without following references.

The semantics of a [URL fragment] that isn't a [JSON Pointer] is undefined.

### Profiles

This media type allows the "profile" media type parameter as defined by [RFC
6906](https://www.rfc-editor.org/rfc/rfc6906).

## Inheriting from [JSON]

JRef inherits all syntax and semantics defined for [JSON] except for the special
case of the reference type which has overlapping syntax with [JSON] objects.

## The "reference" Type

A "reference" represents a web-style uni-directional link to a location in
either the current document or a different resource.

### Syntax

A value that has the syntax of a [JSON] object is considered a "reference" type
if it has a `$ref` property. Otherwise, the value is considered a normal [JSON]
object.

A "reference" SHOULD NOT have properties other than `$ref`. They're reserved
for extending JRef, and the behavior of a "reference" with properties other
than `$ref` is undefined.

A "reference" SHOULD NOT have more than one `$ref` property. As with any name
that's in a [JSON] object more than once, the behavior of a "reference" with
more than one `$ref` is undefined.

The "reference" type is a scalar value that can not be indexed into like a
[JSON] object despite the syntactic similarity with a [JSON] object.

```json
{ "$ref": "https://example.com/example.json#/foo/bar" }
```

### Escaping

In a JRef document, a property name that's two or more `$` followed by `ref`
has one `$` removed. An object with a `$$ref` property is a normal [JSON]
object with a `$ref` property, not a reference.

```json
{ "$$ref": "#/bar" }
```

Implementations MUST escape these names when writing JRef. [JSON Pointer]s use
the unescaped names, so `/$ref` applies to the example above.

### Semantics

The value of `$ref` in a reference SHOULD be a [valid URL string]. It's
resolved with the [URL parser], with the document's URL as the base URL. A
document's URL is the URL it was retrieved from, after any redirects.

References are intended to be transparent the same way they are in most
programming languages. If the user requests the value of a location in a JRef
document that has type "reference", implementations are expected to follow the
reference and present the user with the resulting value.

```json
{
  "foo": { "$ref": "#/bar" },
  "bar": 42
}
```

The value of applying the [JSON Pointer] `/foo` to this document should be 42,
not a reference.

Requesting the value of a reference with a [JSON Pointer] [URL fragment] that
points to a non-existent location in the document MUST NOT result in any value.
Implementations MAY raise an error in this case.

A reference that leads only through other references back to itself MUST NOT
result in any value. Implementations MAY raise an error in this case.

```json
{
  "foo": { "$ref": "#/bar" },
  "bar": { "$ref": "#/foo" }
}
```

```json
{
  "foo": { "$ref": "#/bar" },
  "bar": { "$ref": "#/baz" },
  "baz": { "$ref": "#/foo" }
}
```

A reference to a value that contains the reference makes a recursive structure.
That isn't a cycle, and the document is valid.

```json
{
  "name": "root",
  "children": [{ "$ref": "#" }]
}
```

#### Following a Reference

The [URL scheme] determines the protocol to be used to retrieve the referenced
document. There are no requirements concerning which [URL scheme]s an
implementation must or can support.

When following a [URL] that uses a protocol where the response is self
describing of its media type, implementations MUST respect the declared media
type. For example, an [HTTP] response for `https://example.com/foo` that has
`Content-Type: application/json` MUST be treated as a plain [JSON] document
rather than as a JRef document. That means that any objects with a string
`$ref` property would be of type "object" rather than type "reference".

Following a reference may result in media types other than JRef being returned.
While implementations are not limited to only handling JRef responses, they MUST
raise an error if they encounter a media type they don't support.

When following a [URL] using a protocol where the response is not self
describing of its media type (such as file system access with a [`file:` URL]),
implementations MAY use whatever heuristic they deem necessary to determine the
media type of the response including context hints from the referring document.
If implementations use file extensions as a heuristic, they SHOULD use the [IANA
media types registry] to determine which file extensions map to which media
types.

A reference that includes a [URL fragment] MUST interpret and apply the [URL
fragment] according to the semantics defined for the target document. For
example, if the target document has the media-type `application/json`, the
fragment must be ignored.

Implementations MAY define how non-JRef media types translate to a
JRef-compatible value.

## Security Considerations

### Referential Cycles

A reference cycle has no value, so an implementation that follows references
without noticing a cycle never ends. A recursive structure is valid, so an
implementation that goes through every value with references followed never
ends unless it notices when it's going into the members of a value it's already
in.

### Unbounded References

References can lead to new documents without end, even without a cycle. A
server can answer every reference with a document that has another reference,
or every page of a collection can refer to the next one. Limiting how many
references are followed in a row, and how deep an implementation goes through
values with references followed, keeps a document or a server from making an
implementation retrieve without end.

### Shared Values

A value that's referred to from more than one place is reached once for each
reference, so a small document can have a huge number of values when its
references are followed.

```json
{
  "a": [{ "$ref": "#/b" }, { "$ref": "#/b" }],
  "b": [{ "$ref": "#/c" }, { "$ref": "#/c" }],
  "c": [{ "$ref": "#/d" }, { "$ref": "#/d" }],
  "d": "x"
}
```

With its references followed, `/a` has eight `"x"` values. Each level that's
added doubles them, so 30 levels is over a billion values in a document of
about 2 KB. Going into the members of a value only once, or limiting how many
times values are reached again, limits how much work a document can cause.

### HTTP

Retrieving resources over a network carries certain risks. Implementations can
provide safeguards to protect users, but network safety is generally the
concern of the network engineer of the application using the implementation.

### File System Access

Retrieving resources from the file system carries certain risks. A document
from anywhere but the file system, such as one retrieved over a network, could
refer to the files of whoever follows its references and expose them in
results or errors. Following a reference to a [`file:` URL] only from a
document that was retrieved from a [`file:` URL] prevents that. Where a
document was retrieved from, after any redirects, is what says whether it's a
file, because a document can give itself any identifier. A redirect to a
[`file:` URL] would get around it, so a redirect can't lead to one either.

An absolute [`file:` URL] in a `$ref` says where files are on one machine and
only works there. A [relative-URL string] refers to a file relative to the
document's location, wherever the files are.

Implementations can also limit file system access to specific locations, such
as the root of the application using the implementation, or let users
configure which locations can be referenced.

[JSON]: https://www.rfc-editor.org/rfc/rfc8259
[JSON Pointer]: https://www.rfc-editor.org/rfc/rfc6901
[URL]: https://url.spec.whatwg.org/#concept-url
[valid URL string]: https://url.spec.whatwg.org/#valid-url-string
[URL parser]: https://url.spec.whatwg.org/#concept-url-parser
[URL fragment]: https://url.spec.whatwg.org/#concept-url-fragment
[URL scheme]: https://url.spec.whatwg.org/#concept-url-scheme
[relative-URL string]: https://url.spec.whatwg.org/#relative-url-string
[HTTP]: https://www.rfc-editor.org/rfc/rfc9110
[`file:` URL]: https://url.spec.whatwg.org/#special-scheme
[IANA media types registry]: https://www.iana.org/assignments/media-types/media-types.xhtml
[JSON Reference I-D]: https://datatracker.ietf.org/doc/html/draft-pbryan-zyp-json-ref-03
