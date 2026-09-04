*srcDiff format* represents the difference between two versions of a source
file. It is an extension of [srcML](http://www.srcML.org), with the srcML markup
and source text retained, adding additional elements marking inserted, deleted,
and common content.

A single srcDiff document holds both versions of the source. Selecting common
content and the appropriate side of each change reconstructs either the original
or modified source code exactly. However, the resulting srcML is not necessarily
byte-for-byte identical to the same as separately generated srcML, as unit
metadata such as `filename` and `version` may contain values for both versions.

## The `diff` namespace

srcDiff introduces a single namespace on top of srcML, whose URI is
`http://www.srcML.org/srcDiff` and default prefix is `diff` (this is
configurable). Since only changed code is wrapped in srcDiff elements, a file
with no differences between versions contains no srcDiff elements at all.

## The elements

| Element | Meaning |
|---|---|
| `diff:insert` | Code present only in the modified version |
| `diff:delete` | Code present only in the original version |
| `diff:common` | Code present in both versions |
| `diff:ws` | Inserted or deleted whitespace (spaces, tabs, newlines, etc.) |

`diff:insert` and `diff:delete` wrap the srcML elements and source text that are
part of a change. To keep the XML well formed, common code inside a larger
change is wrapped in `diff:common` rather than constantly closing and reopening
the surrounding element. `diff:ws` makes changed whitespace distinguishable from
the surrounding syntax.

### Reconstructing versions

To reconstruct the original, retain common content and `diff:delete` content.
To reconstruct the modified version, retain common content and `diff:insert`
content. In either case, remove the remaining srcDiff markup after applying
that selection. Content immediately inside `diff:common` belongs to both
versions, even when the `diff:common` element is nested in another diff
element.

## Attributes

`type="replace"` appears on related `diff:delete` and `diff:insert` regions
when both sides are part of one replacement. For example, a renamed identifier
is represented by a deleted old name and an inserted new name. The attribute
marks the replacement, and does not carry a separate pairing identifier.

`type="convert"` marks a syntactic conversion, such as a construct converted
from one form to another. These regions can nest because srcDiff retains common
parts of the converted constructs.

When srcDiff recognizes a move, it emits matching `diff:delete` and
`diff:insert` regions with the same numeric `move` attribute, for example
`move="1"`.

A srcML attribute that differs between versions may be stored as
`attribute="original|modified"`. An empty side of the separator denotes an
attribute present in only one version. Unit `filename` and `version` metadata
are likewise stored as combined values, which is why extracting a revision does
not recreate a separately generated srcML document byte-for-byte.

## Querying srcDiff

srcDiff output is standard XML, so it can be queried with an XPath processor
after binding the `src` and `diff` namespaces. Use normal XPath axes to combine
srcML elements with the diff markup. To find functions that were deleted, look
at the nearest enclosing diff element:

```xpath
//src:function[ancestor::diff:*[1][self::diff:delete]]
```

To find functions that contain deleted content, look at their descendants:

```xpath
//src:function[descendant::diff:delete]
```

Examples:

| Question | XPath predicate |
|---|---|
| Was this element deleted? | `ancestor::diff:*[1][self::diff:delete]` |
| Was this element inserted? | `ancestor::diff:*[1][self::diff:insert]` |
| Does this element contain a deletion? | `descendant::diff:delete` |
| Does this element contain an insertion? | `descendant::diff:insert` |
| Does this element contain any changes? | `descendant::diff:*[self::diff:insert or self::diff:delete]` |
