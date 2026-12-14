*srcDiff format* represents the difference between two versions of a source
file. It is an extension of [srcML](http://www.srcML.org), with the srcML markup
and source text retained, adding additional elements marking inserted, deleted,
and common content.

A single srcDiff document holds both versions of the source. Selecting common
content and the appropriate side of each change reconstructs either the original
or modified source code exactly. However, the resulting srcML is not necessarily
byte-for-byte identical to the same as separately generated srcML, as unit
metadata such as `filename` and `version` may contain values for both versions.

Note that most examples below are excerpts from `srcdiff` output rather than
complete reproductions, showing only the region under discussion. Excerpts are
reproduced exactly.

## A first example

<table>
<tr><th>original.cpp</th><th>modified.cpp</th></tr>
<tr>
<td>

```cpp
int total(int n)
{
    int sum = 0;
    return sum;
}
```

</td>
<td>

```cpp
int total(int n)
{
    int sum = 0;
    sum += n;
    return sum;
}
```

</td>
</tr>
</table>

`srcdiff original.cpp modified.cpp`

```xml
<unit xmlns="http://www.srcML.org/srcML/src"
      xmlns:diff="http://www.srcML.org/srcDiff"
      revision="1.0.0"
      language="C++"
      filename="original.cpp|modified.cpp"><function><type><name>int</name></type> <name>total</name><parameter_list>(<parameter><decl><type><name>int</name></type> <name>n</name></decl></parameter>)</parameter_list>
<block>{<block_content>
    <decl_stmt><decl><type><name>int</name></type> <name>sum</name> <init>= <expr><literal type="number">0</literal></expr></init></decl>;</decl_stmt>
<diff:insert><diff:ws>    </diff:ws><expr_stmt><expr><name>sum</name><diff:ws> </diff:ws><operator>+=</operator><diff:ws> </diff:ws><name>n</name></expr>;</expr_stmt><diff:ws>
</diff:ws></diff:insert>    <return>return <expr><name>sum</name></expr>;</return>
</block_content>}</block></function>
</unit>
```

The `unit` start tag is shown across several lines for width reasons.

The unchanged declaration and `return` carry no srcDiff markup at all since they
are unchanged. Only the added statement is wrapped.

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

For example, this change to KOffice guards a call with a new `if` and renames a
data member:

<table>
<tr><th>original.cpp</th><th>modified.cpp</th></tr>
<tr>
<td>

```cpp
void KisFilterOpSettings::setImage(KisImageSP image)
{
    m_optionsWidget->m_filterOption->setImage(image);
}
```

</td>
<td>

```cpp
void KisFilterOpSettings::setImage(KisImageSP image)
{
    if (m_options) {
        m_options->m_filterOption->setImage(image);
    }
}
```

</td>
</tr>
</table>

```xml
<diff:insert><diff:ws>    </diff:ws><if_stmt><if>if<diff:ws> </diff:ws><condition>(<expr><name>m_options</name></expr>)</condition><diff:ws> </diff:ws><block>{<block_content><diff:ws>
    </diff:ws><diff:common>    <expr_stmt><expr><call><name><name><diff:delete type="replace">m_optionsWidget</diff:delete><diff:insert type="replace">m_options</diff:insert></name><operator>-&gt;</operator><name>m_filterOption</name><operator>-&gt;</operator><name>setImage</name></name><argument_list>(<argument><expr><name>image</name></expr></argument>)</argument_list></call></expr>;</expr_stmt>
</diff:common><diff:ws>    </diff:ws></block_content>}</block></if></if_stmt><diff:ws>
</diff:ws></diff:insert>
```

The whole `if` statement is inserted, but the original call stays common inside it.
Rather than split the insertion into two regions around the call, srcDiff emits
one `diff:insert` and marks the common statement `diff:common`.

### Reconstructing versions

To reconstruct the original, retain common content and `diff:delete` content.
To reconstruct the modified version, retain common content and `diff:insert`
content. In either case, remove the remaining srcDiff markup after applying
that selection. Content immediately inside `diff:common` belongs to both
versions, even when the `diff:common` element is nested in another diff
element, as in the example above.

## Attributes

### Replace

`type="replace"` appears on related `diff:delete` and `diff:insert` regions
when both sides are part of one replacement. For example, a renamed identifier
is represented by a deleted old name and an inserted new name. The attribute
marks the replacement, and does not carry a separate pairing identifier.

Renaming `sum` to `total`:

<table>
<tr><th>Original</th><th>Modified</th></tr>
<tr>
<td>

```cpp
int sum = 0;
sum = sum + 1;
```

</td>
<td>

```cpp
int total = 0;
total = total + 1;
```

</td>
</tr>
</table>

Each occurrence is marked inside its own `name` element:

```xml
<name><diff:delete type="replace">sum</diff:delete><diff:insert type="replace">total</diff:insert></name>
```

In context, the declaration reads:

```xml
<decl_stmt><decl><type><name>int</name></type> <name><diff:delete type="replace">sum</diff:delete><diff:insert type="replace">total</diff:insert></name> <init>= <expr><literal type="number">0</literal></expr></init></decl>;</decl_stmt>
```

Nothing in the markup ties the three renamed occurrences to one another.

A replacement is not just limited to identifiers though. Code that is too
dissimilar to diff is replaced as a whole (see [why rules](srcDiff-Rules#why-rules)).

### Convert

`type="convert"` marks a syntactic conversion, such as a construct converted
from one form to another. These regions can nest because srcDiff retains common
parts of the converted constructs.

A `for` loop rewritten as a `while` with the same condition:

<table>
<tr><th>Original</th><th>Modified</th></tr>
<tr>
<td>

```cpp
void f()
{
    for (i = 0;
         i < n;
         ++i)
    {
        g(i);
    }
}
```

</td>
<td>

```cpp
void f()
{
    while (i < n)
    {
        g(i);
    }
}
```

</td>
</tr>
</table>

```xml
<diff:delete type="convert"><for>for<diff:insert type="convert"><while>while<diff:common> </diff:common><diff:delete><control>(<init><expr><name>i</name><diff:ws> </diff:ws><operator>=</operator><diff:ws> </diff:ws><literal type="number">0</literal></expr>;</init><diff:ws>
         </diff:ws><diff:common><condition><diff:insert>(</diff:insert><expr><name>i</name> <operator>&lt;</operator> <name>n</name></expr><diff:delete type="replace">;</diff:delete><diff:insert type="replace">)</diff:insert></condition>
</diff:common><diff:ws>         </diff:ws><incr><expr><operator>++</operator><name>i</name></expr></incr>)</control><diff:ws>
</diff:ws></diff:delete><diff:common>    <block>{<block_content>
        <expr_stmt><expr><call><name>g</name><argument_list>(<argument><expr><name>i</name></expr></argument>)</argument_list></call></expr>;</expr_stmt>
    </block_content>}</block></diff:common></while></diff:insert></for></diff:delete>
```

The deleted `for` and the inserted `while` are both marked `type="convert"` and
are interleaved rather than emitted as two unrelated loops. The body is one
`diff:common` region shared by both and the condition `i < n` survives inside
another, so only the `init` and `incr` of the `for` are deleted outright.

### Move

When srcDiff recognizes a move, it emits matching `diff:delete` and
`diff:insert` regions with the same numeric `move` attribute, for example
`move="1"`.

Reordering two functions so that `a` follows `b`:

```xml
<diff:delete move="1"><function><type><name>void</name></type><diff:ws> </diff:ws><name>a</name><parameter_list>()</parameter_list><diff:ws>
</diff:ws><block>{<block_content><diff:ws>
    </diff:ws><expr_stmt><expr><call><name>p</name><argument_list>()</argument_list></call></expr>;</expr_stmt><diff:ws>
</diff:ws></block_content>}</block></function></diff:delete>
```

A matching `diff:insert move="1"` region, with the same content, appears after
`b`. The shared `move="1"` is what identifies the two regions as one move.
Unlike `type="replace"`, the `move` attribute does pair the regions.

### Versioned attributes

A srcML attribute that differs between versions may be stored as
`attribute="original|modified"`. An empty side of the separator denotes an
attribute present in only one version. Unit `filename` and `version` metadata
are likewise stored as combined values, which is why extracting a revision does
not recreate a separately generated srcML document byte-for-byte.

<table>
<tr><th>Original</th><th>Modified</th></tr>
<tr>
<td>

```cpp
class P
{
public:
    int x;
};
```

</td>
<td>

```cpp
struct P
{
    int x;
};
```

</td>
</tr>
</table>

```xml
<diff:delete type="convert"><class>class<diff:insert type="convert"><struct>struct<diff:common> <name>P</name>
<block>{<diff:delete><private type="default"><diff:ws>
</diff:ws></private></diff:delete><public type="|default"><diff:delete>public:</diff:delete>
    <decl_stmt><decl><type><name>int</name></type> <name>x</name></decl>;</decl_stmt>
</public>}</block>;</diff:common></struct></diff:insert></class></diff:delete>
```

The `public` region exists in both versions (being explicit in the original and
implicit in the modified). srcDiff records this as `type="|default"`. The `filename`
attribute in the first example is the same mechanism with both sides populated.

## Querying srcDiff

srcDiff output is standard XML, so it can be queried with an XPath processor
after binding the `src` and `diff` namespaces. Use normal XPath axes to combine
srcML elements with the diff markup.

For example, if `delta.xml` records that a call was added to the function `f`,
this prints the names of the functions containing insertions:

```console
$ xmllint --shell delta.xml
/ > setns src=http://www.srcML.org/srcML/src diff=http://www.srcML.org/srcDiff
/ > cat //src:function[descendant::diff:insert]/src:name
 -------
<name>f</name>
```

To find functions that were deleted look at the nearest enclosing
diff element:

```xpath
//src:function[ancestor::diff:*[1][self::diff:delete]]
```

To find functions that contain deleted content look at their descendants:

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
