# Arguments: positional, named, arity

Named and positional arguments may be mixed freely in the command line.
## Which members become arguments (verified — critical)

If ANY member of the command struct carries an argument UDA
(`NamedArgument`/`PositionalArgument`/`Command`), then ONLY annotated members
become command-line arguments — un-annotated members are silently ignored
(no argument is created for them; they keep their default values). Only when
the struct has NO argument UDAs at all does EVERY data member become a named
argument (that's the "zero-UDA quickstart" mode). So when you annotate some
members, remember to annotate every member you want on the command line.

Also note (compile error otherwise): chained UDA modifiers need the
`@( ... )` wrapper — `@(NamedArgument("all").Description("..."))` compiles,
`@NamedArgument("all").Description("...")` does not.

## PositionalArgument UDA

## PositionalArgument UDA

```d
PositionalArgument()
PositionalArgument(string placeholder)
PositionalArgument(uint position)
PositionalArgument(uint position, string placeholder)
```

| Name          | Type     | Required | Description |
|---------------|----------|----------|-------------|
| `position`    | `uint`   | no       | Zero-based position. If omitted, order = order of member declaration. |
| `placeholder` | `string` | no       | Name shown in help text; defaults to the member name. |

```d
struct Params1
{
    @PositionalArgument
    string firstName;

    @PositionalArgument("lastName")   // custom placeholder in help
    string arg;
}
```

Rules enforced by the parser (verified):

- Mixing positioned (`@PositionalArgument(0)`) with non-positioned
  (`@PositionalArgument`) declarations in one command is NOT allowed.
- Positions must be consecutive, starting at 0, no gaps or repeats.
- A positional argument must not take a variable number of values, except the
  LAST one.
- Optional positional arguments must come after required ones.
- A command with a default subcommand may not have an optional positional
  argument.
- Positional arguments are REQUIRED by default.
- Positional arguments must have at least one value (arity ≥ 1).

## NamedArgument UDA

```d
NamedArgument(string[] names...)               // variadic list of names
NamedArgument(string[] shortNames, string[] longNames)
```

| Name         | Type          | Description |
|--------------|---------------|-------------|
| `names`      | `string[]...` | Name(s) usable in the command line; defaults to member name. |
| `shortNames` | `string[]`    | Explicit short names (used with `Config.shortNamePrefix`). |
| `longNames`  | `string[]`    | Explicit long names (used with `Config.longNamePrefix`). |

### Naming rules (verified — critical)

- If names are NOT given explicitly: **single-character** names become SHORT
  names (`-a`), **multi-character** names become LONG names (`--foo`).
  A single-character member `x` therefore only answers to `-x`, never `--x`.
- If names ARE given via the variadic form, the same single/multi character
  split applies to each provided name.
- To register the SAME text as both short and long name, use the two-array
  form: `@NamedArgument(["x"], ["x"]) int x;` (then both `-x` and `--x` work).
- Member names are used verbatim — no case conversion of any kind:
  `myFlag` → `--myFlag`, `some_number` → `--some_number`.
- Short names may be longer than one character and long names may be a single
  character, but only via the explicit forms above.

```d
struct Params
{
    @NamedArgument
    string greeting;                       // --greeting

    @NamedArgument
    string a;                              // -a  (single char => short name)

    @NamedArgument(["name", "first-name", "n"])
    string name;                           // --name, --first-name, -n

    @NamedArgument("family", "last-name")
    string family;                         // --family, --last-name

    @NamedArgument(["m", "middle"], ["middle", "middle-name"])
    string middle;                         // -m, -middle, --middle, --middle-name
}
```

A `@NamedArgument` without parentheses can annotate a whole block of members
(parentheses optional):

```d
@NamedArgument
{
    int number;        // --number
    bool boolean;      // --boolean
    void boolean2(bool value) {}          // --boolean2 (callback flag)
    string unused = "some default value"; // --unused with default
}
```

### Equivalent command-line usages (defaults: short `-`, long `--`, assign `=`)

Short name `n`: `-n John` ≡ `-n=John`; for single-char short names also
`-nJohn` (assign char may be omitted). With `Config.bundling = true`,
`-ab` ≡ `-a -b`, and `-abc=foo` bundles two flags plus `--c=foo`.

Long name `name`: `--name John` ≡ `--name=John`.

Bundling internals: for `-abc` with no argument named `abc`, argparse tries
`-a bc` if `a` accepts a value, else `-a -bc`; unknown leading name → error.

## Required / Optional

- Positional arguments are **required** by default; named arguments are
  **optional** by default.
- Add `.Required` / `.Optional` to either UDA to override:

```d
struct T
{
    @(PositionalArgument(0, "a").Optional)
    string a = "not set";

    @(NamedArgument.Required)
    int b;
}
// verified: CLI!T.parseArgs(t, ["-b", "4"])  =>  T("not set", 4)
```

Missing required arguments are all reported at once, with descriptions:

```
Error: The following arguments are required:
  --input INPUT    File to read the data from
  destination      Where to upload the result
```

## Arity (number of values per occurrence)

Two syntaxes for multiple values:

- `--arg value1 value2 ...` (repeated occurrences or variadic mode)
- `--arg=value1,value2,...` (`Config.assignChar` + `Config.valueSep`)

UDA modifiers:

```d
NumberOfValues(size_t num)          // exact count
NumberOfValues(size_t min, size_t max)
MinNumberOfValues(size_t min)
MaxNumberOfValues(size_t max)
```

Verified example:

```d
struct T
{
    @(NamedArgument.NumberOfValues(1,3)) int[] a;
    @(NamedArgument.NumberOfValues(2))   int[] b;
}
// CLI!T.parseArgs(t, ["-a","1","-a","2","-a","3","-b","4","-b","5"])
//   => T([1,2,3],[4,5])
// with enum Config config = { variadicNamedArgument: true }:
// CLI!(config, T).parseArgs(t, ["-a","1","2","3","-b","4","5"])
//   => T([1,2,3],[4,5])
```

### Default arity by destination type

| Type                  | Default arity | Notes |
|-----------------------|:-------------:|-------|
| `bool`                | 0 | value only via `--flag=true` |
| string or scalar      | 1 | converted with `std.conv.to` |
| static array          | length of array | use arity UDAs for ranges |
| dynamic array         | 1 ... ∞ | one value appended per occurrence |
| associative array     | 1 ... ∞ | `key=value` pairs |
| `function ()`         | 0 | boolean-flag-like |
| `function (string)`   | 1 | |
| `function (string[])` | 1 ... ∞ | |
| `function (RawParam)` | 1 ... ∞ | |

### Arguments with no value

```d
@(NamedArgument.AllowNoValue(10)) int a;   // "--a" alone => a = 10; "--a 30" => 30
@(NamedArgument.ForceNoValue(20)) int b;   // "--b" alone => b = 20; "--b 30" => error
```

(verified: `-a` → 10, `-a 30` → 30, `-b` → 20, `-b 30` fails with
`Unrecognized arguments: ["30"]`). Signatures:
`AllowNoValue(VALUE)(uda, VALUE valueToUse)`,
`ForceNoValue(VALUE)(uda, VALUE valueToUse)` — write them as
`@(NamedArgument.AllowNoValue(10))`.

## End of named arguments

An entry equal to `Config.endOfNamedArgs` (default `--`) makes everything
after it positional, even if it looks like a named argument or subcommand
(empty string disables the feature):

```d
struct T
{
    @NamedArgument    string a;
    @NamedArgument    string b;
    @PositionalArgument string[] args;
}
// verified: CLI!T.parseArgs(t, ["-a","A","--","-b","B"])
//   => T("A", "", ["-b","B"])
```

## Environment variable fallback

`EnvFallback("VAR")` on positional or named arguments:

1. command-line value wins;
2. else if the env var is set (even to empty string), its value is parsed
   exactly like one command-line value;
3. else the member keeps its initializer value.

A value from the environment satisfies `Required`.

```d
struct T
{
    @(PositionalArgument.EnvFallback("XDG_RUNTIME_DIR"))
    string dir;

    @(NamedArgument.EnvFallback("USER"))
    string user;
}
```

## Restricting allowed values

```d
@(NamedArgument.AllowedValues("apple", "pear", "banana"))
string fruit;
// verified: --fruit apple ok; --fruit kiwi => parse fails
```

Signature: `AllowedValues(TYPE)(uda, TYPE[] values...)`. For `enum`
destination members the allowed values are automatically the enum
identifiers; customize per-member with the standalone `@AllowedValues(...)`
UDA on the enum member (see types.md).
