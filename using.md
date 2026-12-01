# Running Jock

## Evaluate a program

```
$ echo 'let x = 2; x + 40' > m.jock
$ zsh tools/jockc.sh run m.jock
42
```

*The terminal prints the value as a noun. A noun is a number or a pair of
nouns; here it is `42`.*

Call the script by its path from wherever you are — it finds the compiler
relative to itself, not to you. The program's path, and any `--data-dir`, are
relative to **your** directory.

## Put every flag before the verb

`jockc.sh [flags] <verb> <file>`. The verb comes last, after the flags. A flag
placed after the verb or the filename does not work, and does not always say
so:

```
$ zsh tools/jockc.sh run m.jock --diag
42
```

That asked for JSON and got prose, with no warning. `--data-dir` in the wrong
place is louder and worse:

```
$ zsh tools/jockc.sh check --data-dir crates/jockc/hoon/lib m.jock
/Users/neal/Code/jock/tools/check.sh:shift:70: shift count must be <= $#
jockc: cannot read the check report: JSONDecodeError('Expecting value: line 1 column 1 (char 0)')
```

Move the flags before the verb.

## Ask only for the type

```
$ zsh tools/jockc.sh check m.jock
Nat
```

*The terminal prints the type, here `Nat`.*

`check` never runs the program. A program that typechecks and would crash at
runtime still checks green. That is by design.

## See the Nock

```
$ zsh tools/jockc.sh nock m.jock
[8 [[1 2] [8 [[9 [4 [0 1.125.899.906.842.622]]] [9 [2 [10 [[6 [[0 6] [1 40]]] [0 2]]]]]]]]]
```

*The terminal prints the formula the program compiles to, as a noun.* Read it
to reason about cost or jets.

## Get JSON instead of prose

```
$ zsh tools/jockc.sh --diag run m.jock
{"status": "ok", "value": 42}
$ zsh tools/jockc.sh --diag check m.jock
{"status":"ok","type":"Nat"}
```

*`run` answers `status` and `value`; `check` answers `status` and `type`.*
This is the form to parse. The two differ in whitespace and not in shape.

A refusal answers the same way, with the position and the report:

```
$ zsh tools/jockc.sh --diag check bad.jock
{"status":"refused","tag":"mint-op-aura","line":1,"col":14,"module":null,
 "report":["refused: %mint-op-aura at 1:14","  1 | let x = 2; x + \"oops\"",
 "    |              ^","  hint: [%mint-op-aura '+' p=1 q=14]"]}
```

*`status` is `ok` or `refused`. On a refusal, `tag` is the machine name and
`report` is the lines a person reads.* Parse `status` and `tag`; show `report`.

## Use the native compiler

Add `--native`. The verbs, the flags and the exit codes are the same, and it
is fast enough for an editor loop:

```
$ zsh tools/jockc.sh --native run m.jock
42
$ zsh tools/jockc.sh --native --diag check m.jock
{"status":"ok","type":"Nat"}
```

*The answers match the Hoon compiler's, shape for shape.* The native binary
is built on demand, so the first `--native` call is slow and later ones are
not. It is not on your `PATH` and does not need to be.

## Build a bootable kernel

An example with a `// kernel: N` trailer builds to a `[poke peek load state]`
quad — the four arms a NockApp host calls.

Pass `--data-dir`; it is the only way a program finds a library. Without it,
`import` fails with `%mint-import`.

```
$ zsh tools/kern.sh --data-dir crates/jockc/hoon/lib \
    --manifest counter.libs examples/counter.jock counter.jam
kernel jam: counter.jam
```

*The terminal prints `kernel jam: counter.jam`, and `counter.libs` lists the
modules the kernel imports:*

```
# jock module manifest (name<TAB>sha256<TAB>path)
# scope: transitive import closure of examples/counter.jock
# modules: 1
nockapp	68935dd3...	crates/jockc/hoon/lib/nockapp.jock
```

## Build the chain package first, if the kernel imports it

```
$ zsh tools/pkg.sh pkg/chain-core.hoon pkgs/chain.jam
package: pkgs/chain.jam (3814856 bytes, sha256 c6e5ce38...)
```

*The terminal prints the path, the size and the hash.* Build this before
`examples/chainkernel.jock`, which fails `%mint-import` without it.

## Run a kernel

jojo is the host, and it boots any jam of this shape. Give the jam an absolute
path, because you leave the Jock tree to do this:

```
$ cd ~/Code/zorp/jojo
$ cargo run -- /path/to/counter.jam
```

*The log reports `kernel_jam_bytes`, then `Boot source: fresh kernel state`.*

Each jam gets its own instance, named by the file stem, so two jams keep
separate state. State persists between runs. Logging is INFO; `RUST_LOG=error`
quiets it.

## Use the REPL

jojo's default jam *is* the REPL, built by `tools/repl.sh`. Run it with no
argument:

```
$ cd ~/Code/zorp/jojo
$ RUST_LOG=error cargo run -q
let y = 7;
ok
y * 6
42
exit
bye
```

*A statement ending `;` answers `ok` and stays in scope. An expression answers
its value.* `:nock <expr>` shows a formula. `exit`, `:q` or Ctrl-D ends it.

## Fire a trap jam directly

To evaluate a program with no kernel and no host:

```
$ zsh tools/value.sh m.jock v.jam
value jam: v.jam
$ honk-kick v.jam out.jam
```

*`value.sh` writes a jammed trap; `honk-kick` fires `[9 2 0 1]` and writes the
jam of the product to `out.jam`.* The product here is two bytes, the jam of
`42`. `value.sh` takes `--data-dir` and `--manifest` like `kern.sh`.

## Run a jam from a release

A release ships one `.jam` per kernel example, a `.libs` manifest beside each,
`TOOLCHAIN.txt` and `SNAPSHOT.txt` for provenance, and `SHA256SUMS`. Check a
jam against `SHA256SUMS`, then run it with jojo as above.

## Edit with completion and diagnostics

`zsh tools/jockc.sh --native lsp` starts the language server on stdio. The
VSCode client is `editors/vscode`, installed by symlink:

```
$ ln -s "$PWD/editors/vscode" ~/.vscode/extensions/jock-0.2.0
```

*Not verified here:* no editor session was driven for this page, so what you
see when it works is not stated. The server reports its version from the
crate version.

## Write an Urbit agent

`urbit/desk/` holds the agents — `counter.jock`, `httpecho.jock`,
`claydemo.jock`, `irisdemo.jock` and the `jael-*` family — and
`tools/modules.sh` typechecks every one of them.

*Not verified here:* installing a desk needs a ship, which this page's author
did not have. The install and start commands are therefore not stated.
