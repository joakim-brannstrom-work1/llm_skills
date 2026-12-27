---
name: d-argparse
description: >-
  Build command-line interfaces in D programs with the argparse library
  (github.com/andrey-zherikov/argparse, 2.x line): declare positional and named
  arguments as UDAs on a struct, automatic type conversion (scalars, enums,
  arrays, AAs, counters, callbacks), subcommands including nested ones, the
  CLI!() mixin entry points, Config customization, help generation, ANSI
  styling, shell completion, and parsing customization. Use when writing,
  reviewing, or debugging D code that parses command-line arguments with this
  library. Triggers on: argparse D, D argparse, D command line parser,
  NamedArgument, PositionalArgument, SubCommand, CLI mixin, dub argparse,
  @Command UDA, matchCmd.
version: 1.0.0
---

# argparse for D — command-line argument parsing

`import argparse;` — declare the CLI as a `struct` whose members carry UDAs
(`@NamedArgument`, `@PositionalArgument`, `@Command`, ...); the library
converts argv into member types, generates help, validates restrictions, and
dispatches subcommands. Self-contained: the library source is NOT assumed
available.

## When to Use

- Writing or debugging a D program whose CLI uses the `argparse` package.
- Reviewing code that uses `argparse` (UDAs, `CLI!`, `SubCommand`, `Config`).
- NOT for Python's argparse or other D CLI libraries.

## Rules (verified pitfalls — read before writing code)

1. Member names are used verbatim: `myFlag` → `--myFlag` (no kebab conversion).
2. Single-character members become SHORT names only (`-x`, never `--x`);
   multi-character become long only (`--foo`). Override with
   `@NamedArgument("x", "x")`.
3. Subcommand name = struct type name verbatim (`deployCmd` → `deployCmd`);
   choose names/aliases with `@Command("deploy", "dep")`.
4. Named args consume ONE value per occurrence by default (`--a 1 2` takes
   only `1`): use `--a=1,2,3`, repeat the flag, or set
   `Config.variadicNamedArgument: true`.
5. `MutuallyExclusive()` / `RequiredTogether()` require parentheses.
6. `Config` is compile-time: `enum Config cfg = { ... };` + `CLI!(cfg, T)`.
   `helpPrinterFactory`/`errorHandler` must be non-capturing; `errorHandler`
   must be `nothrow`.
7. Positionals: consecutive from 0, no gaps/repeats, no mixing
   positioned/non-positioned, only the LAST may be variadic, optional must
   follow required, none allowed with a default subcommand.
8. `newMain` arity decides unknown-arg behavior: 1 param → error; 2 params
   `(CMD, string[] unrecognized)` → forwarded.
9. `matchCmd` handlers must be exhaustive over the subcommand types.
10. Bool flags take a value only via `--flag=true`; `--no-flag` negation;
    accepted values (case-insensitive): true/yes/y, false/no/n.
11. `-h` prints help, does NOT call newMain, exit 0. Disable with
    `Config.addHelpArgument: false`.
12. `--` ends named-argument parsing; everything after is positional.
13. If ANY member has an argument UDA, ONLY annotated members become
    arguments; un-annotated members are silently ignored.
14. Chained UDA modifiers need the `@( ... )` wrapper:
    `@(NamedArgument("all").Description("..."))`.

## Workflow

1. Setup: clone the repo, add a dub path dependency (see
   `references/setup-and-quickstart.md`; it also covers version notes, all
   entry points, `Result`, `printHelp`).
2. Model the CLI as one struct per command; annotate members; `@Command` for
   subcommand names.
3. Entry point: `mixin CLI!T.main!newMain` (programs); `CLI!(cfg, T).parseArgs`
   (tests/libraries); `parseKnownArgs` for pass-through of unknown args.
4. Add a `Config` only when defaults don't fit.
5. Verify: `-h` output; missing-required and unknown-arg error cases.
6. Subcommand dispatch: `SubCommand!T` + exhaustive `matchCmd`, or
   `CLI!(c1, c2).main` with `newMain` overloads.

## References

- `references/setup-and-quickstart.md` — setup, 2.x-vs-1.x notes, entry
  points, `newMain` contract, `Result`, `printHelp`.
- `references/arguments.md` — UDA signatures, naming, required/optional,
  arity, `--`, env fallback, which members become arguments.
- `references/types.md` — bools, numbers, enums, arrays, AAs, counters,
  callbacks, custom types.
- `references/subcommands.md` — `SubCommand!T`, `Default!T`, aliases, nested
  subcommands, parent-arg semantics, `matchCmd`.
- `references/config-help-styling.md` — every `Config` field, help
  generation, error handling, custom printers, ANSI styling.
- `references/advanced.md` — customization pipeline, restrictions + exact
  error texts, shell completion.
- `references/recipes.md` — 7 verified programs: minimal CLI, feature tests,
  nested-subcommand tool, completer, custom Config, main-less testing.