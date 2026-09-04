*srcDiff rules* are the domain knowledge that decides how a change is
represented.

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

## Rule assignment

Every srcML construct is created with a match rule, a nesting rule, and, where
applicable, a convertibility rule attached to it. Constructs with no
convertibility rule can never be reported as a conversion, and constructs with
no nesting rule can never be reported as a container.
