`srcdiff` is the command-line tool that computes [srcDiff XML](srcDiff-XML)
from two versions of source code. It translates each side to
[srcML](http://www.srcML.org), differences the two ASTs, and
writes the result as either srcDiff XML or as a human-readable output.

Currently the supported languages are C, C++, and Java. When given more than
one pair of inputs (or a directory or a file list) it stores every file
in a single srcDiff archive.

## Overview

```sh
srcdiff [OPTIONS] <original_src_input modified_src_input>... [-o <srcDiff_outfile>] 
```

Inputs are supplied as the original followed by the modified. Each
element of a pair can be either a file or a directory.

Examples:
```sh
# Two files to srcDiff XML
srcdiff oldmain.cpp newmain.cpp

# Write to a file
srcdiff old/main.cpp new/main.cpp -o main.cpp.xml

# Several pairs and directories all collected into one archive
srcdiff a1.cpp b1.cpp a2.cpp b2.cpp olddir newdir -o project.xml
```

By default, the language is inferred from the file's extension.
If this fails, use `-l <lang>` to force it.

## General options

| Option | Description |
|---|---|
| `-h`, `--help` | Show help |
| `-V`, `--version` | Show the current srcDiff version |
| `-o`, `--output <file>` | Output filename (defaults to stdout) |
| `--files-from <file>` | Read input pairs from a file, one `original\|modified` pair per line, instead of listing them on the command line |
| `-v`, `--verbose` | Verbose output |
| `-q`, `--quiet` | Silence messaging |

## Parsing options

These control how the source is parsed prior to differencing.

| Option | Description |
|---|---|
| `-l`, `--language <lang>` | Source language (`C`, `C++`, or `Java`) |
| `-n`, `--archive` | Force the output to be a srcDiff archive |
| `-t`, `--src-encoding <enc>` | Input source encoding (defaults to `ISO-8859-1`) |
| `-x`, `--xml-encoding <enc>` | Output XML encoding (defaults to `UTF-8`) |
| `-f`, `--filename <name>` | Specify a unit attribute filename  that is different than the actual filename |
| `-s`, `--src-version <ver>` | Set the `version` attribute on the archive root |
| `--register-ext <ext=lang>` | Map a file extension to a language (e.g. `--register-ext cxx=C++`) |
| `--xmlns[:prefix]=<url>` | Set the default namespace URI, or the prefix, for a namespace |
| `--position` | Emit extra position information for srcML elements |
| `--tabs <n>` | Tab stop size (default is `8`) |
| `--no-xml-decl` | Omit the XML declaration (useful when embedding the output) |
| `--cpp-markup-if0` | Markup the contents of `#if 0` regions |
| `--cpp-text-else` | Leave `#else` / `#elif` contents as text |
| `-m`, `--method <list>` | Comma-separated diff methods: `group-diff` or `no-group-diff` (default `group-diff`) |

## View options

By default `srcdiff` emits srcDiff XML. To instead render a more human
readable diff, choose a view. Every option in this group only takes
effect alongside `--unified` or `--side-by-side`.

| Option | Description |
|---|---|
| `-u`, `--unified` | Colorized unified diff |
| `-y`, `--side-by-side <tabsize>` | Colorized side-by-side diff (This cannot be combined with `-u` )|
| `-C`, `--context <n>` | How many lines of context to show around each edit in the unified view: `all`/`-1` for the entire file, or `function` for the enclosing function (default `3`, requires `-u`) |
| `--theme <name>` | Syntax highlighting theme. `default` and `monokai` are built-in, or provide a custom theme file |
| `--html` | Emit the unified/side-by-side view as HTML |
| `--highlight <level>` | Syntax highlighting level (`none`, `partial` (default), or `full`) |
| `-w`, `--ignore-space` | Ignore whitespace differences |
| `-W`, `--ignore-all-space` | Ignore all whitespace (This cannot be combined with `-w`) |
| `-c`, `--ignore-comments` | Ignore comment differences |
