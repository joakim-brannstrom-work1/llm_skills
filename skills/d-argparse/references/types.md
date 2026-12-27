# Supported destination types

Text from the command line is converted to the type of the data member.
Numeric (`std.traits.isNumeric`) and string (`std.traits.isSomeString`) types
are converted with `std.conv.to` — `int`, `uint`, `double`, `string`, `wstring`,
`dstring` all work out of the box (verified):

```d
struct T { int i; uint u; double f; string s; wstring w; dstring d; }
// CLI!T.parseArgs(t, ["-i","-5","-u","8","-f","12.345","-s","sss","-w","www","-d","ddd"])
```

## Boolean flags

Destination types treated as flags: `bool`, `void f(bool)`, `void f()`.

| Command line            | Result |
|-------------------------|--------|
| `-b` / `--boo`          | `true` |
| `-b=<value>` / `--boo=<value>` | `<value>` parsed as bool |
| `--no-b` / `--no-boo`   | `false` (negation) |
| `-b <value>` / `--boo <value>` | error |

Accepted `<value>` strings (case-insensitive): `true`, `yes`, `y` → true;
`false`, `no`, `n` → false. A value is accepted ONLY with the assign char
(`Config.assignChar`, default `=`), never as a separate entry.

Negation with `no-` prefix is available for `bool` and `f(bool)` members.
`void f()` cannot be negated. Disable negation with `.Negatable(false)`
(useful when the name itself starts with `no-`):

```d
struct T
{
    @NamedArgument
    bool color;                     // --color and --no-color

    @(NamedArgument.Negatable(false))
    bool force;                     // --force only

    @(NamedArgument("no-cache").Negatable(false))
    bool noCache;                   // --no-cache only
}
// verified: CLI!T.parseArgs(t, ["--no-color","--no-cache"]) => color=false, noCache=true
//           --no-force / --no-no-cache => unrecognized arguments
```

## Enums

Enum destination members validate that the value matches an enum identifier;
the help screen shows `{apple,pear}` style value lists:

```d
struct T
{
    enum Fruit { apple, pear };
    Fruit a;
}
// verified: -a apple and -a=pear both parse
```

Custom command-line values for individual members (e.g. names with illegal
identifier characters) via the standalone `@AllowedValues` UDA ON THE ENUM
MEMBER. Note: when used, the identifier itself is ignored — list it too if it
should still be accepted:

```d
struct T
{
    enum Fruit
    {
        apple,
        @AllowedValues("no-apple", "noapple")
        noapple
    };
    Fruit a;
}
// verified: -a=no-apple and -a noapple both => T.Fruit.noapple
```

## Arrays (1D and 2D)

- 1D array: each occurrence appends one element; with `=`/valueSep syntax a
  comma-separated list appends that many.
- 2D array: occurrences are grouped as they appear; each group is appended.

```d
struct T { int[] a; int[][] b; }
// verified: ["-a=1,2,3", "-a", "4,5"]  => a == [1,2,3,4,5]
// verified: ["-b=1,2,3", "-b", "4,5"]  => b == [[1,2,3],[4,5]]
```

## Associative arrays

AA with simple value type; expected format `key=value` per value
(`Config.assignChar` joins name and values, `Config.assignKeyValueChar` joins
key and value, `Config.valueSep` separates pairs):

```d
struct T { int[string] a; }
// verified: ["-a=foo=3,boo=7", "-a", "bar=4,baz=9"]
//   => ["foo":3, "boo":7, "bar":4, "baz":9]
```

## Counter

Counts occurrences of the argument (like `-vvv` verbosity):

```d
struct T { @(NamedArgument.Counter) int v; }
// verified: ["-v","-v","-v"] => T(3)
// with Config.bundling=true: ["-vv","-v"] => T(3)
```

## Callbacks

A function-typed member is CALLED when the argument appears (return value
ignored). Supported signatures:

```d
void func()              // boolean flag, cannot be negated, arity 0
void func(string)        // exactly one value
void func(string[])      // zero or more values
void func(RawParam)      // zero or more values, full context
```

```d
struct T
{
    int a_;
    string[] b_;
    string[][] c_;

    @NamedArgument
    {
        void a() { a_++; }
        void b(string s) { b_ ~= s; }
        void c(string[] s) { c_ ~= s; }
    }
}
// verified: ["-a","-b","1","-c","q,w", "-a","-b","2","-c","e,r", "-a","-b","3","-c","t,y"]
//   => T(3, ["1","2","3"], [["q","w"],["e","r"],["t","y"]])
```

(`-c q,w` works because `string[]` callback arity is 1..∞ with the default
value separator; each occurrence appends one group.)

## Custom types

Any type works if you provide a `Parse` function (string → your type):

```d
struct Value { string a; }
struct T
{
    @(NamedArgument.Parse((string s) { return Value(s); }))
    Value s;
}
// verified: -s foo => T(Value("foo"))
```

See advanced.md for the full customization pipeline (PreValidation/Parse/
Validation/Action) and all accepted function signatures.

## Param / RawParam

Customization functions may receive the whole argument context:

```d
template Param(VALUE_TYPE)
struct Param
{
    const(Config)* config;   // the Config used for parsing
    string name;             // name as typed in command line incl. prefix,
                             // or placeholder for positional arguments
    VALUE_TYPE value;        // the argument values
}

alias RawParam = Param!(string[]);   // "raw" values from the command line
```

`Parse` accepts `void parse(ref ParseType receiver, RawParam param)` style
functions to get both the raw values and the config (see advanced.md).
