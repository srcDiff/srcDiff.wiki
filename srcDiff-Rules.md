*srcDiff rules* are the domain knowledge that decides how a change is
represented.

## Why rules

The smallest tree edit is oftentimes not the most understandable one. Take this
example:

<table>
<tr><th>original.java</th><th>modified.java</th></tr>
<tr>
<td>

```java
public static boolean isStoragePolicyXAttr(XAttr xattr) {
    return xattr != null && xattr.getNameSpace() == XAttrNS
        && xattr.getName().equals(STORAGE_POLICY_XATTR_NAME);
}
```

</td>
<td>

```java
public static String getStoragePolicyXAttrPrefixedName() {
    return XAttrHelper.getPrefixedName(XAttrNS,
        STORAGE_POLICY_XATTR_NAME);
}
```

</td>
</tr>
</table>

A tree differencer minimizing edits can pair up whatever happens to be alike,
such as `XAttr` with `String`, however, srcDiff instead reports one function deleted and
another inserted:

```xml
<diff:delete type="replace"><function>...</function></diff:delete><diff:insert type="replace"><function>...</function></diff:insert>
```

## Application

srcDiff traverses both the original and modified [srcML](http://www.srcML.org)
trees and, at each level, runs a sequence diff over an element's children.
That sequence diff classifies each child as one of the following:

| Result | Meaning |
|---|---|
| **common** | Identical in both versions |
| **delete** | Present only in the original |
| **insert** | Present only in the modified |
| **change** | Original children replaced by modified children |

The rules operate only on the change case. For a changed pair of constructs,
srcDiff checks whether the change can be refined into something more meaningful
than just a set of delete and inserts. One of the following outcomes is
chosen:

1. **Match**: the two constructs are the same kind of element and are related,
   so srcDiff descends into their children and diffs them recursively.
2. **Convert**: the two constructs are different kinds of element but one is a
   reshaping of the other
3. **Nest**: one construct's subtree contains the other, so the change is
   recorded as new code wrapped around existing code.
4. **None**: no rule accepts the pair and thus it stays a separate delete and
   insert.

Each outcome corresponds to a category of rules, all resting on a common
similarity measure.

For example, take this change:

<table>
<tr><th>Original</th><th>Modified</th></tr>
<tr>
<td>

```cpp
int foo = 42;
```

</td>
<td>

```cpp
extern int foo = ANSWER;
```

</td>
</tr>
</table>

The srcML trees of this is as follows:

```mermaid
graph TD
    subgraph Original
        a1[decl_stmt] --> a2[decl]
        a2 --> a3[type] --> a4["name: int"]
        a2 --> a5["name: foo"]
        a2 --> a6[init]
        a6 --> a7["="]
        a6 --> a8[expr] --> a9["literal: 42"]
    end
    subgraph Modified
        b1[decl_stmt] --> b2[decl]
        b2 --> b3[type]
        b3 --> b10["specifier: extern"]
        b3 --> b4["name: int"]
        b2 --> b5["name: foo"]
        b2 --> b6[init]
        b6 --> b7["="]
        b6 --> b8[expr] --> b9["name: ANSWER"]
    end
```

srcDiff then takes the `decl`, `type`, and `init` markers and matches them with
their counterparts so that their children are compared in turn. The `specifier`
exists only in the modified version. The two `expr` elements have no text in
common and thus are not matched and instead one replaces the other. The result is a
single tree (green inserted, red deleted, and the rest is common):

```mermaid
graph TD
    c1[decl_stmt] --> c2[decl]
    c2 --> c3[type]
    c3 --> c10["specifier: extern"]:::ins
    c3 --> c4["name: int"]
    c2 --> c5["name: foo"]
    c2 --> c6[init]
    c6 --> c7["="]
    c6 --> c8[expr]:::del --> c9["literal: 42"]:::del
    c6 --> c11[expr]:::ins --> c12["name: ANSWER"]:::ins
    classDef ins fill:#c8e6c9,stroke:#2e7d32,color:#000
    classDef del fill:#ffcdd2,stroke:#c62828,color:#000
```

Which is written as:

```xml
<decl_stmt><decl><type><diff:insert><specifier>extern</specifier><diff:ws> </diff:ws></diff:insert><name>int</name></type> <name>foo</name> <init>= <diff:delete type="replace"><expr><literal type="number">42</literal></expr></diff:delete><diff:insert type="replace"><expr><name>ANSWER</name></expr></diff:insert></init></decl>;</decl_stmt>
```

## Similarity

Similarity is the decider on which category the change falls under. Two
constructs are considered similar when they are either textually similar or
syntactically similar. A short construct must match almost entirely to count as
similar, where as a large construct is allowed proportionally more difference
while still counting.

## Match rules

Match rules apply when the two constructs have the same element type (same
srcML tag and namespace). The default rule accepts a match when the two
constructs are similar. For example, an `expr_stmt` or a `decl_stmt` can match
on the similarity of its inner expression even when the surrounding statement
changed.

A matched pair is diffed recursively, so a small edit inside of an
otherwise unchanged function is reported precisely instead of as a wholesale
replacement of said function.

Some elements match even when little of their text does. An argument list is
always matched, so adding the first argument to `update();` to get
`update(true);` marks only the argument:

```xml
<expr_stmt><expr><call><name>update</name><argument_list>(<diff:insert><argument><expr><literal type="boolean">true</literal></expr></argument></diff:insert>)</argument_list></call></expr>;</expr_stmt>
```

Declarations with the same name are matched. Changing
`QTextDocument * m_document;` to `QTextDocumentPtr m_document;` changes the type
within one declaration:

```xml
<decl_stmt><decl><type><name><diff:delete type="replace">QTextDocument</diff:delete><diff:insert type="replace">QTextDocumentPtr</diff:insert></name><diff:delete><diff:ws> </diff:ws><modifier>*</modifier></diff:delete></type> <name>m_document</name></decl>;</decl_stmt>
```

## Convertibility rules

Convertibility rules apply when the two constructs have different element
type, but one is a syntactic reshaping of the other. srcDiff first checks
whether the target type is convertible to the source type at all, then applies a
construct-specific test:

| Constructs | Accepted when |
|---|---|
| `if_stmt`, `while`, `for`, `foreach` | the condition text is unchanged |
| `class`, `struct`, `union`, `enum`, `interface` | the type name is unchanged |
| `if` / `else` / `elseif` clauses | swapping one clause form for another (not `if` to `if`) |
| `expr_stmt`, `return`, `decl_stmt` | their inner expressions are similar |
| `public` / `private` / `protected` | the access region is reshaped |
| `extends` / `implements` / `permits` | one supertype clause becomes another (Java specific) |

A conversion keeps the common parts of both constructs, so a `for` loop
rewritten as a `while` with the same condition is shown as that targeted
change rather than as two unrelated loops.

A statement can also be converted. Changing `bool ok = openUrl(url);` into
`openUrl(url);` turns a `decl_stmt` into an `expr_stmt` and keeps the call similar:

```xml
<diff:delete type="convert"><decl_stmt><diff:insert type="convert"><expr_stmt><diff:delete><decl><type><name>bool</name></type><diff:ws> </diff:ws><name>ok</name><diff:ws> </diff:ws><init>=<diff:ws> </diff:ws><diff:common><expr><call><name>openUrl</name><argument_list>(<argument><expr><name>url</name></expr></argument>)</argument_list></call></expr></diff:common></init></decl></diff:delete><diff:common>;</diff:common></expr_stmt></diff:insert></decl_stmt></diff:delete>
```

## Nesting rules

Nesting rules apply when one construct's subtree contains the other. A simple
example is guarding an existing statement with a new `if`.

A nest is accepted when the inner construct's type is nestable inside the
outer one, and the best matching descendant of the container is similar enough
to the counterpart that the nesting is more economical than treating the two as
seperate edits. Different containers permit different contents:

| Container | Representative nestable contents |
|---|---|
| `block`, `if`, `while`, `for`, `foreach`, `try`, `catch` | statements, declarations, blocks, comments, and other control structures |
| `expr`, `call`, `condition` | `expr`, `call`, `operator`, `literal`, `name` |
| `name` | a `name` nested inside a call, expression, type, or argument |
| `class`, `struct`, `union`, `enum` | member functions, declarations, and nested type definitions |
| `operator`, `comment` | accepted purely on similarity |
| `extern` | anything (always nestable) |

Since a nesting is recognized only when the enclosed construct is
present on both sides, wrapping a statement in a new conditional is recorded as
an inserted `if` around common code, keeping the unchanged statement out of the
change.

For example, wrapping `delete m_document;` in `if (m_frames.isEmpty())`:

```xml
<diff:insert><if_stmt><if>if<diff:ws> </diff:ws><condition>(<expr><call><name><name>m_frames</name><operator>.</operator><name>isEmpty</name></name><argument_list>()</argument_list></call></expr>)</condition><diff:ws> </diff:ws><block>{<block_content><diff:ws>
    </diff:ws><diff:common><expr_stmt><expr><operator>delete</operator> <name>m_document</name></expr>;</expr_stmt>
</diff:common></block_content>}</block></if></if_stmt><diff:ws>
</diff:ws></diff:insert>
```

## Rule assignment

Every srcML construct is created with a match rule, a nesting rule, and, where
applicable, a convertibility rule attached to it. Constructs with no
convertibility rule can never be reported as a conversion, and constructs with
no nesting rule can never be reported as a container.
