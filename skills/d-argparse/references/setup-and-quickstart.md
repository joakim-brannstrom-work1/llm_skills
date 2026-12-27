# Setup and calling the parser

## Library facts

- Repo: https://github.com/andrey-zherikov/argparse (D language, BSL-1.0).
- Single import `argparse` re-exports: `argparse.api.ansi`,
  `argparse.api.argument`, `argparse.api.argumentgroup`, `argparse.api.cli`,
  `argparse.api.command`, `argparse.api.enums`, `argparse.api.restriction`,
  `argparse.api.subcommand`, plus `Config`, `DefaultHelpPrinter`, `HelpPrinter`,
  `HelpInfo` structs, `Param`/`RawParam`, `Result`, `Style`.
- `argparse.ansi` is a separate, dependency-free submodule for coloring
  arbitrary text (see config-help-styling.md).
- dub package name: `argparse`. Master (2.x) has no version tag; dub shows
  e.g. `1.3.0+commit.128.gfb8fedb`.
- Version: this skill describes the **2.x line** (git master; dub shows
  `1.3.0+commit.128.gfb8fedb` because master carries no tag). **2.x has
  breaking changes vs 1.x** (e.g. `variadicNamedArgument` now defaults to
  `false`); 1.x docs live on the repo's `release/1.x` branch. Verified with
  LDC 1.43 / DUB 1.42 on Linux; library CI targets dmd-2.108.1+/2.111+,
  ldc-latest on Linux/Windows/macOS.

## dub.json (verified)

```json
{
  "name": "myapp",
  "targetType": "executable",
  "sourcePaths": ["source"],
  "importPaths": ["source"],
  "dependencies": {
    "argparse": { "path": "/path/to/argparse" }
  }
}
```

Build with `dub build` (works with DUB 1.42 / LDC 1.43; library CI uses
dmd 2.108.1/2.111 and ldc-latest).

## The CLI template

```d
template CLI(Config config, COMMAND)      // main template, one command struct
template CLI(Config config, COMMANDS...)  // convenience: wraps COMMANDS into
                                           // a struct with SubCommand!COMMANDS
alias CLI(COMMANDS...) = CLI!(Config.init, COMMANDS);  // default Config
```

`Config` is always a compile-time argument: `enum Config cfg = { ... };`
then `CLI!(cfg, T)`.

### Entry point 1: `mixin CLI!(...).main!newMain` (recommended)

Injects `int main(string[] argv)`: parses `argv[1..$]`, calls `newMain`.

```d
import argparse;

struct T
{
    string a;
    string b;
}

mixin CLI!T.main!((args)
{
    // 'args' has type T (compile-time assertable:
    //   static assert(is(typeof(args) == T)); )
    import std.stdio: writeln;
    args.writeln;
    return 0;   // returning int is optional; then it is the exit code
});
```

`newMain` contract (verified against library unittests):

- First parameter: the command struct type `COMMAND` (may be `ref` — works
  even for non-copyable structs with `@disable this(this)`/`opAssign`, and
  for `class` commands, which are allocated with `new`).
- Optional second parameter `string[]`: if present, argparse parses only
  KNOWN arguments and passes unrecognized ones there (instead of erroring).
- Return type: `void` or `int` (int becomes the exit code).
- Functions, function templates, delegates and lambdas all work as `newMain`.
- If `-h`/`--help` was given, help is printed and `newMain` is NOT called
  (exit code 0).

Two-parameter example (unknown args forwarded):

```d
struct cmd1 { string a; }
struct cmd2 { string b; }

mixin CLI!(cmd1, cmd2).main!((args, unparsed)
{
    import std.stdio: writeln;

    // 'args' is cmd1 or cmd2 (CLI!(c1,c2) wraps them in SubCommand and
    // dispatches via std.sumtype.match before calling newMain)
    static if(is(typeof(args) == cmd1))
        writeln("cmd1: ", args);
    else static if(is(typeof(args) == cmd2))
        writeln("cmd2: ", args);
    else
        static assert(false);

    static assert(is(typeof(unparsed) == string[]));
    writeln("unparsed: ", unparsed);
    return 0;
});
```

With multiple `COMMANDS...`, `newMain` must be callable with every command
type; the idiomatic way is overloads (verified, from the library examples):

```d
struct sum { int[] numbers; }
struct min { int[] numbers; }
struct max { int[] numbers; }

int main_(max cmd) { import std.algorithm: maxElement;
                     writeln("max = ", cmd.numbers.maxElement(int.min)); return 0; }
int main_(min cmd) { import std.algorithm: minElement;
                     writeln("min = ", cmd.numbers.minElement(int.max)); return 0; }
int main_(sum cmd) { import std.algorithm: sum;
                     writeln("sum = ", cmd.numbers.sum); return 0; }

mixin CLI!(sum, min, max).main!main_;
```

### Entry point 2: `CLI!(...).parseArgs` (low level)

```d
Result parseArgs(ref COMMAND receiver, string[] args)
```

- `args` excludes argv[0].
- Returns `Result` (castable to `bool`; see below). Errors on unrecognized
  arguments and prints `Error: ...` to stderr (or calls `Config.errorHandler`).
- Works in tests/library code without a `main`:

```d
struct COMMAND { string a; string b; }

int main(string[] argv)
{
    COMMAND cmd;
    if(!CLI!COMMAND.parseArgs(cmd, argv[1..$]))
        return 1; // parsing failure (already reported)
    return 0;
}
```

### Entry point 3: `CLI!(...).parseKnownArgs` (partial parsing)

```d
Result parseKnownArgs(ref COMMAND receiver, string[] args, out string[] unrecognizedArgs)
Result parseKnownArgs(ref COMMAND receiver, ref string[] args)   // unknown args left in `args`
```

Does NOT error on unknown arguments; success means "all KNOWN arguments
parsed". Verified example:

```d
struct T { string a; }

auto arguments = [ "-a", "A", "-c", "C" ];
T result;
assert(CLI!T.parseKnownArgs(result, arguments));       // true
assert(result == T("A"));
assert(arguments == ["-c", "C"]);                      // ref overload keeps unknowns
```

### Completion entry points

- `mixin CLI!(...).mainComplete;` — `main` that only runs the completer.
- `CLI!(...).complete(string[] args)` — returns exit code; call it yourself
  from your own `main`.
- `CLI!(...).completeArgs(string[] args)` — returns `string[]` of possible
  completions for the last argument.
- Compiling the same program with `-version=argparse_completion` turns
  `CLI!(...).main!newMain` into the completer's main (use a different `-of`
  output file).
Details and the generated `init`/`complete` completer subcommands:
see advanced.md "Shell completion".

## Result

```d
struct Result
{
    static enum Success;                       // success value
    static auto Error(T...)(int resultCode, string msg, T extraArgs);
    int exitCode() const;                      // for returning from main
    bool isSuccess() const;
    bool isError() const;
    bool isHelpWanted() const;                 // -h/--help was requested
    bool opCast(T : bool)() const;             // == isSuccess
}
```

- `Result.Error(code, msg, extraArgs)` builds `msg ~ text(extraArgs)`;
  supports ANSI styling inside `msg`.
- On parse failure from `parseArgs`, `exitCode` is `Config.errorExitCode`
  (default 1).
- In customization functions (Parse/Validation/Action/...) return `bool`
  (`true` = ok) or `Result` (`Result.Success` / `Result.Error(...)`).

## Free function `printHelp`

Print a help screen for a command (or a subcommand stack) outside of parsing:

```d
void printHelp(Config config, COMMAND...)()                       // to stdout
void printHelp(Config config, COMMAND...)(void delegate(string) sink)
```

Usage: `printHelp!(Config.init, Program)((s) => stderr.write(s));`
The `COMMAND...` list is the subcommand hierarchy starting at the top level,
e.g. `printHelp!(cfg, TOP, SUB1, SUB1_2)`. Renders through
`Config.helpPrinterFactory` if set.
