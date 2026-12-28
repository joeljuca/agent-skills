---
name: janet-programming
description: Guides Janet language programming and package development — language features, idioms, jpm/bundle tooling, pkgs registry publishing, testing, CI, FFI/native modules, and ecosystem conventions. Use when writing or reviewing Janet code, creating or packaging a Janet library, debugging Janet builds/tests, or when a task mentions janet, jpm, project.janet, or the janet-lang ecosystem.
---

# Janet Programming & Package Development

## Overview

Janet (https://janet-lang.org) is a small Lisp that compiles to its own bytecode VM, written in C by Andrew Couch (https://bakpakin.com). It is embeddable (`janet.c` + `janet.h`), has fibers, PEGs, immutable-by-default data, and a batteries-included standard library. The ecosystem is small and deliberate: one build tool (jpm), one package registry (janet-lang/pkgs), and a recently added built-in installer (bundle).

Current stable: v1.43.1 (Nov 2026); cadence ~2–4 minor releases/year, Keep-a-Changelog style. License is MIT throughout the core ecosystem.

## When to Use

- Writing or reviewing `.janet` source files
- Creating a new Janet package, `project.janet`, or `bundle/` directory
- Publishing to the janet-lang/pkgs registry
- Debugging `jpm build` / `jpm test` / CI failures
- Bridging a C library into Janet (FFI vs `declare-native`)
- Any task mentioning janet, jpm, jimage, or Janet macros/fibers/PEGs

## The Language in a Nutshell

### Data types — immutable by default

| Mutable           | Immutable         | Use for                      |
| ----------------- | ----------------- | ---------------------------- |
| `array` `@[...]`  | `tuple` `(...)`   | vectors, fixed-shape records |
| `table` `@{...}`  | `struct` `{:k v}` | maps, options bags           |
| `buffer` `@"..."` | `string` `"..."`  | text / binary data           |

`@`-prefix creates the mutable variant. Prefer returning new values; reach for `buffer`/`array`/`table` only when mutation is genuinely needed (accumulation, builders).

### Naming and style

- **Kebab-case everywhere**: `(def max-retries 3)`, `(defn parse-header ...)`. This is the documented convention, not just a preference.
- Privacy by trailing dash: `defn-`, `def-`, `var-` keep bindings module-local.
- No official style guide; the de-facto baseline is **spork's formatter** (`spork/fmt`, CLI `janet-format`). `jandent` is the alternative. `jpm` has no `fmt` verb — run the formatter from a shell script or a `phony` rule.
- Thread pipelines idiomatically: `(-> x (f) (g))`, `(->> x ...)`, `-?>` for nil-short-circuit.

### Functions

```janet
(defn greet
  `Greet someone by name.`
  [name &keys {:prefix prefix}]        # &keys / &named → called as :prefix "hi"
  (string prefix name))

(greet "joel" :prefix "hey, ")         # ⇒ "hey, joel"
```

- Docstring placement: **before** the arg tuple for `defn`, **after** the value for `def`.
- Long strings use backticks and preserve newlines — that's how multi-line docs are written.
- `(doc sym)` in the REPL renders a Markdown subset (paragraphs, single-level lists, fenced code). Docstrings ARE the API docs; the core API page is generated from them.

### Modules

```janet
(import mypkg)                # mypkg.jimage → mypkg.janet → mypkg/init.janet → mypkg.<native>
(import mypkg :as p :only [f] :prefix "")   # :fresh bypasses the module cache
(import ./relative/path)      # relative imports resolve against the current file
```

A module is just its environment table; `(import x)` returns that table. Modules are cached — use `:fresh` when reloading. To call an imported macro from inside your own macro, use `as-macro` (authoritative answer from bakpakin, janet-lang/janet discussion #988).

### Errors — signals and fibers

```janet
(defn safe-div [a b]
  (try
    (/ a b)
    ([err fib] {:error err})))          # catch: err value, fiber

(error "boom")                          # raise a signal on the current fiber
```

Errors are _signals_ delivered to _fibers_; `try` is the standard handler form. For an exported API, either return a Janet value or signal an error — don't leak raw error codes without documenting them.

### Other core features worth knowing

- **Keyword args**: `&keys`/`&named` in the definition, `:key value` at the call site.
- **Destructuring** in parameter tuples: `{:keys [a b]}` style patterns work.
- **PEGs** (`peg/compile`, `peg/match`) are the stdlib parser combinator — prefer them over hand-rolled parsers for any grammar work.
- **Fibers/threads**: `ev/` async I/O loop (libuv-based in the C impl), `thread/new` for OS threads. One interpreter per OS thread — never share an interpreter across threads; message-pass instead.
- **Macros** are ordinary functions that run at compile time; `defmacro`-style via `(def ... (fn ...))` with splicing — read `docs/macros.html` before writing non-trivial ones.

## Ecosystem & Tooling

### jpm — the build/project tool (canonical, maintenance mode)

```janet
# project.janet — must be at repo root
(declare-project
  :name "my-package"                 # lower-kebab, matches repo name
  :description `One sentence about it.`
  :version "0.1.0"
  :author "Name <email>"
  :license "MIT"
  :url "https://github.com/you/my-package"
  :repo "git+https://github.com/you/my-package.git"
  :dependencies ["spork"])           # or [{:url "..." :tag "v1.2.3"}]

(declare-source                      # pure Janet package
  :prefix "my-package"
  :source ["my-package/init.janet"])

(declare-native                      # C module → build/*.so + static archive
  :name "my-package/native"
  :source @["c/module.c"]
  :headers ["c/module.h"]
  :cflags [...] :ldflags [...]
  :defines {"FEATURE" true})

(declare-executable :entry "bin/main.janet" :install true)
```

Commands: `jpm deps` (fetch git deps) → `jpm build` (compile natives into `build/`) → `jpm test` → `jpm install` (or `jpm install <git-url>`). `jpm test` walks `test/` recursively, runs each `.janet`, patches module paths so built natives load **without installing**, prints `✓ All tests passed.` or exits 1. `jpm repl` gives a REPL in that same patched environment. `jpm new <name>` scaffolds the canonical layout.

Env knobs (jpm config): `JANET_MODPATH`, `JANET_HEADERPATH`, `JANET_LIBPATH`, `JANET_BINPATH`, `JANET_BUILDPATH`, `JANET_PATH`. **`$JANET_PATH` is the runtime module search path for the `janet` binary itself** — set it in CI so a freshly built janet finds your modules (`JANET_PATH=$PWD` / `JANET_PATH=.` is the common trick for in-tree tests).

**jpm is in maintenance mode.** Don't build tooling that depends on new jpm features; keep `project.janet` compatible with older jpm.

### bundle — the modern built-in installer (Janet ≥ ~1.38)

The `janet` binary ships a `bundle` module (`bundle/install`, `bundle/uninstall`, `bundle/list`, manifest-tracked installs): a package carrying `bundle/info.jdn` + `bundle/init.janet` installs with `janet --install .` — no jpm needed. Best practice (as jaylib does): **ship both** — `project.janet` first (required for the registry), plus `bundle/` for modern installs.

### janet-lang/pkgs — the package registry

Publish by opening a PR that edits `pkgs.janet` (alphabetical listing, name + URL). Hard requirements:

1. Works with `jpm`: `project.janet` at repo root; `jpm install <git-url>` must succeed.
2. `project.janet` carries `:name` (lower-kebab = repo name), `:author`, `:description`, `:license`, `:url`, `:repo`, and `:dependencies` if any.
3. A `LICENSE` file in the root (MIT is the ecosystem default).

Tier-1 expectations (effectively required for quality): README with overview, usage examples, install instructions **including any wrapped native libraries/system deps**, and caveats; test suite verified against the latest stable Janet.

### spork — companion utility library

"Companion project" to janet: utility modules plus the `janet-format`, `janet-netrepl` and `janet-pm` scripts. Less stable than core. The community-blessed formatter lives here.

### Testing

- **testament** (most common): `(use testament)`, `(deftest name ...)`, `(is (= a b))`, `(run-tests)`; dependency `:dependencies ["https://github.com/pyrmont/testament"]`.
- **judge** (inline snapshots): install as a tagged dep `{:url ".../judge.git" :tag "v2.11.0"}`; you write `(test expr)`, the runner fills in expected values into `.tested` files.
- **Plain `assert`** (the `jpm new` template style) is perfectly acceptable for small packages: `test/basic.janet` with `(use ../mypkg/init)` + `(assert (= ...))`.
- Convention: tests live in `test/*.janet`, driven by `jpm test`. Test both the pure-Janet layer and any native layer.

### CI (GitHub Actions patterns)

- Core janet: `make clean && make && make test` matrix over ubuntu/macOS/Windows, plus an **ASan/UBSan job** (`CFLAGS="-g -O2 -fsanitize=address,undefined"`).
- Package-level (spork pattern): matrix of janet refs = `heads/master` **and** several release tags; build janet from source, `sudo make install`, then build+test the project.
- Lighter (testament pattern): download the latest release tarball, export `JANET_PATH`/`JANET_HEADERPATH`/`JANET_LIBPATH`, run `for f in test/*.janet; do janet "$f"; done`.
- Reusable action exists: `pyrmont/action-janet-test`.
- Many first-party wrappers (sqlite3, jaylib) have **no** CI — that's a gap, not a norm.

### Docs & publishing aids

- Docstrings → `documentarian` (generates `api.md`) or `janet-md-doc`; core uses its own `tools/gendoc.janet` (`make docs`).
- CHANGELOG format: `## <version> - <date>` entries from day one (jpm scaffold generates it).
- Version pinning: dependencies are pinned by `:tag "vX.Y.Z"`; tag your own releases.
- README structure observed across real wrappers: title + one-liner → runnable example → Install (`jpm install <url>`) → Building (incl. `git submodule update --init --recursive` when applicable) → Using the system library → Testing → Caveats (min upstream version, unsupported platforms) → Design → Credits.

## Native Code: FFI vs `declare-native`

### The decision

- **FFI** (built-in `ffi` module): x86-64, **non-Windows only** (since 1.23.0). No varargs, no general callbacks (use a C trampoline), `ffi/malloc` memory is **not** GC-tracked, and buffers from `ffi/pointer-buffer` aren't followed by the GC. Convenient but "lacks the flexibility, safety, and speed of bindings written against the Janet C API."
- **`declare-native` C module**: full power — callbacks, error-code conversion, struct lifetimes, Windows. Costs a C toolchain at build time.
- **Hybrid** (the documented recommendation): thin C glue for the hard parts + FFI for simple value-in/value-out calls.

Rule of thumb: a large callback-heavy C API (libav\*, libcurl-style) → C glue module. Simple value-returning API on POSIX → FFI is fine.

### C function discipline (the 4-step pattern)

```c
#include <janet.h>

JANET_FN(cfun_hello, "(hello)", "Say hello.") {
    janet_fixarity(argc, 0);                    // 1. check arity
    // 2. extract args into locals BEFORE any call back into Janet
    return janet_cstringv("Hello!");            // 3-4. logic, then return or janet_panicf
}

JANET_MODULE_ENTRY(JanetTable *env) {
    JanetReg cfuns[] = {
        {"hello", cfun_hello, "Doc string."},
        {NULL, NULL, NULL}
    };
    janet_cfuns(env, "mymod", cfuns);
}
```

### Native pitfalls (learned the hard way)

1. **Panics are setjmp/longjmp** — C resources are NOT cleaned up on panic (no RAII, no `finally`). Free manually before panicking, use `janet_smalloc` scratch memory, or keep state in Janet-managed memory.
2. **`argv` invalidation** — never hold pointers into the Janet stack across any call that may grow it (`janet_call`, `janet_pcall`, running Janet code). Extract everything first.
3. **GC can't see `malloc`** — anything the GC must track goes in an abstract type with a finalizer; values held only in C locals need `janet_gcroot`/`janet_gcunroot` pairs (always unrooted). Re-entrant calls may trigger a collection.
4. **Test natives under ASan/valgrind** — mirror the core CI's sanitizer job.
5. **One interpreter per OS thread**; never touch one interpreter from two threads. Don't share FFI bindings across threads — create them in the thread that uses them.
6. **Static MUSL builds disable dynamic modules and the FFI** — document as unsupported.
7. `declare-native` builds both a shared lib and a static archive — don't confuse the two when wiring `:lflags`. The `:embedded` argument is discouraged by the jpm docs; prefer separate artifacts.
8. Build-time feature detection: shell out to `cc`/`pkg-config` at `project.janet` evaluation time (jurl/sqlite3 pattern); env-var escape hatches like `JANET_SYSTEM_SQLITE=1` for vendored-vs-system choices.

### Reference wrappers (patterns to copy)

| Repo                    | Strategy                                                                      |
| ----------------------- | ----------------------------------------------------------------------------- |
| janet-lang/sqlite3      | vendored amalgamation + `pkg-config` system-lib toggle                        |
| janet-lang/jaylib       | vendored source via git submodule, per-OS `os/which` flags                    |
| janet-lang/juv          | vendored libuv, per-OS source lists, `:embedded` entry                        |
| cosmictoast/jurl        | system libcurl, hybrid `declare-source` + `declare-native`, build-time probes |
| Techcable/janet-msgpack | vendored C lib + hand-written Janet encoder, Python cross-check tests         |

## Engineering Culture

- **Small and deliberate.** Core is essentially one author (bakpakin) plus a handful of maintainers; changes land through GitHub Discussions/RFCs (e.g. the style-guide discussion #560), not a large formal process.
- **Docs-first.** Docstrings are the API documentation and feed the generated reference; every public binding gets one.
- **MIT everywhere.** janet, jpm scaffold templates, and nearly all packages.
- **Pure-Janet reimplementation is the house style** for parsers (JSON, YAML, compression, bigint) over pulling in C dependencies — prefer a small pure-Janet dependency when one exists.
- **Official wrappers live in the janet-lang org** (sqlite3, jaylib, juv, spork, pkgs).
- **Conservative tooling.** jpm is frozen in maintenance mode rather than rewritten; the newer `bundle` mechanism was added alongside it, and the registry still requires jpm — compatibility is valued over churn.
- **Community:** GitHub Discussions + Zulip (janet.zulipchat.com); homepage links editor tooling info (emacs, helix, kakoune, neovim, vim, vscode all supported).
- **Learning resources:** "Janet for Mortals" (janet.guide) is the book; Learn X in Y Minutes; janetdocs.org tutorials; `janet-lang.org/docs` for the canonical reference.

## Common Recipes

Run tests in-tree without installing:

```bash
JANET_PATH=. jpm test
```

Scaffold + iterate:

```bash
jpm new my-package && cd my-package
jpm build && jpm test
```

Check what a symbol does from the CLI:

```bash
janet -e '(doc import)'
```

Install a package from git (what the registry requires to work):

```bash
jpm install git+https://github.com/user/repo.git
```

## Pitfalls Checklist (before shipping a Janet package)

- [ ] `project.janet` at root, `declare-project` first, all seven pkgs fields present
- [ ] lower-kebab `:name` matches repo name; root `LICENSE` file exists
- [ ] kebab-case symbols; every public binding has a docstring; internals use `defn-`
- [ ] `test/*.janet` passes under `jpm test`, including from a clean checkout
- [ ] README documents system/native dependencies and caveats (Windows? static MUSL?)
- [ ] CI runs latest stable Janet **and** master; one ASan job if there's C code
- [ ] CHANGELOG uses `## <version> - <date>`; releases are git-tagged
- [ ] If jpm-maintenance-mode is a concern: also ship `bundle/info.jdn` + `bundle/init.janet`
- [ ] Native code: no `argv` pointers held across Janet calls; gcroot pairs balanced; panic paths free C resources
