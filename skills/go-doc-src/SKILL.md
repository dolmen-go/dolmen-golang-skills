---
name: go-doc-src
description: Use when about to read Go code outside the working tree — a dependency in the module cache (~/go/pkg/mod), the standard library ($GOROOT/src) or vendor/ — with cat, sed, grep or Read, including mid-task while debugging or executing a plan. Typical cues — a panic, stack trace or compiler error pointing into such a file; checking which methods or fields a library type has before calling it; needing a function's actual implementation rather than guessing from its name or signature. Also for requests like "how does X work internally", "show me the source of Y", "what does this stdlib/vendored function do".
license: Apache-2.0
compatibility: Requires the Go toolchain (the `go` command) on PATH.
metadata:
  author: Olivier Mengué
  version: "0.3.0"
---

# Go doc source lookup

Go code outside the working tree (another package, a dependency, the standard
library) is read with `go doc`, not by opening files under `~/go/pkg/mod`,
`$GOROOT/src` or `vendor/` with `cat`, `sed`, `grep` or Read. `go doc` resolves
the module version selected by `go.mod`, build tags and import paths, and prints
just the declaration you asked for (with its doc comment) instead of a whole file
or an arbitrary line range.

This holds even when you already have a file path and line number, from a stack
trace, a compiler error or `go mod download -json`: look up the enclosing symbol
instead.

## Quick reference

| Need | Command |
|---|---|
| API of a type: declaration, fields, methods | `go doc <pkg>.<Type>` |
| Doc of one method or field | `go doc <pkg>.<Type>.<Method\|Field>` |
| Package API overview, one line per symbol | `go doc -short <pkg>` |
| Full package documentation | `go doc -all <pkg>` |
| Implementation of a function, method or type | `go doc -src <pkg>.<Symbol>` |
| Implementation of a method | `go doc -src <pkg>.<Type>.<Method>` |
| Unexported symbol | add `-u` |
| Exact identifier (no case-folding) | add `-c` |

`<pkg>` is an import path (`net/http`), a relative import path within the current
module, or a package name that is unambiguous in context.

## From a stack trace frame

Convert the frame's function name into a query, and add `-u -c`, since frame names
are exact and often unexported:

| Frame | Query |
|---|---|
| `net/http.(*Client).do(...)` | `go doc -src -u -c net/http.Client.do` |
| `sync/atomic.(*Pointer[...]).Load(...)` | `go doc -src -u -c sync/atomic.Pointer.Load` |
| `example.com/m/pkg.T.Method(...)` | `go doc -src -u -c example.com/m/pkg.T.Method` |
| `example.com/m/pkg.(*T).run.func1(...)` | `go doc -src -u -c example.com/m/pkg.T.run` |
| `example.com/m/pkg.Serve.func2(...)` | `go doc -src -u -c example.com/m/pkg.Serve` |

In short, drop `(*` and `)` around the receiver, drop type parameters `[...]`, and
strip `.funcN` closure suffixes, which leaves the enclosing function. Closure
names are not symbols: querying one fails with `too many periods in symbol
specification`.

## Where to run it

- **Inside the module that depends on the package** (the usual case), use
  `go doc <pkg>.<Symbol>`. It shows the version selected by `go.mod`.
- **Outside any module that requires it**, `go doc <pkg>.<Symbol>` fails with
  `no required module provides package`. Pass the version and the symbol as
  separate arguments: `go doc -src <pkg>@<version> <Symbol>`. Standard-library
  packages work from anywhere.

## Exported vs. unexported, and case matching

Without `-u`, only exported identifiers resolve. Looking up an unexported one
fails with `doc: no symbol <name> in package <pkg>`.

By default, lower-case letters in the query match either case, while upper-case
letters match exactly. So `net/http.client` silently returns the exported
`http.Client`, and a lower-case query matching several symbols prints all of
them. When you know the exact identifier, add `-c`. A wrong-case name then fails
instead of returning a different symbol.

## When reading the file is still right

Read the file directly when you need what `-src` leaves out: the adjacent helpers,
package-level vars or consts it relies on, or the overall file structure. Even
then, start with `go doc -src` on the symbol. Its body usually names the helpers,
and you can look those up the same way.

## Red flags

| About to… | Instead |
|---|---|
| `sed -n 'N,Mp'` or Read a range of a file under `~/go/pkg/mod` | `go doc -src -u -c` on the frame's or enclosing symbol |
| `grep '^func (x \*T)'` in a dependency to list its methods | `go doc <pkg>.T` |
| `go mod download -json` or `go env GOMODCACHE` to find a module's directory | `go doc` resolves it |
| Guess a library's behavior from a method name | `go doc -src <pkg>.<Type>.<Method>` |
