# Subcommands (including nested ones)

A command struct enumerates its subcommands with a `SubCommand!(...)` member:

```d
struct cmd1 {}
struct cmd2 {}
struct cmd3 {}

struct T
{
    // subcommand name = type name by default (verbatim: cmd1, cmd2, cmd3)
    SubCommand!(cmd1, cmd2, cmd3) cmd;
}
```

`SubCommand!(Commands...)` behaves like `std.sumtype.SumType` with additions:

- it allows NO command to be chosen (subcommands are optional unless
  `Config.requireSubCommand`);
- it supports at most one default subcommand (`Default!T`);
- members: `bool isSetTo(T)() const`, `bool isSet() const` (always true when
  a default exists), copy-construct/assign from any `Commands` type;
- `Default!COMMAND` is a marker struct that marks `COMMAND` as default; it is
  erased before being stored in the internal SumType.

Verified basics:

```d
T t;
assert(CLI!T.parseArgs(t, []));                       // no subcommand chosen
assert(CLI!T.parseArgs(t, ["cmd1"]));                 // t == T(SubCommand(cmd1.init))
assert(t.cmd.isSetTo!cmd1);
```

## Dispatching: matchCmd

`matchCmd` is like `std.sumtype.match` adapted to `SubCommand`
(`matchCmd!handlers(sc)`). Handlers MUST be exhaustive over all command types
(compile error otherwise: "No matching handler for types `X`"). When no
subcommand is set, `matchCmd` returns the `init` of the handler result type
(or does nothing for void).

Handler forms (all verified):

```d
prog.cmd.matchCmd!(
    (MaxCmd cmd) { ... },        // explicit type + name
    (.min)          { ... },     // shorthand; type must be visible at this scope
    (sum cmd)       { ... }
);

// extracting a value:
string f;
prog.cmd.matchCmd!((Program p) { p.cmd2.matchCmd!( (A a){...}, (B b){...} ); });
```

Pitfall: the `.TypeName` shorthand resolves types at the point of instantiation
— types declared INSIDE a function/unittest block are not visible to it
("undefined identifier"); use the explicit `(TypeName v)` form there.

## Common arguments across subcommands

Regular arguments of the top-level (parent) struct are shared by all
subcommands and are recognized BEFORE and AFTER the subcommand name
(verified):

```d
struct sum {}
struct max {}

struct Program
{
    int[] numbers;                 // --numbers, common to all subcommands
    SubCommand!(sum, max) cmd;
}

enum Config config = { variadicNamedArgument: true };

T t;
assert(CLI!(config, T).parseArgs(t, ["min", "-n", "1", "2", "3"]));
// parent's named args after subcommand selection:
assert(CLI!T.parseArgs(t2, ["cmd1", "--foo", "FOO"]));  // t2.foo == "FOO"
```

(Note the `variadicNamedArgument: true` needed for `-n 1 2 3` to feed the
array in one occurrence.)

## Nested subcommands (verified)

A subcommand struct may itself contain a `SubCommand` member — nest as deep as
needed. Command line: `parent [parent-args] child [child-args] grandchild ...`

```d
struct buildCmd { string flag; }
struct cleanCmd {}

struct deployCmd
{
    string target;                       // --target
    SubCommand!(buildCmd, cleanCmd) what; // nested subcommands
}

struct Program
{
    string verbose;                      // --verbose
    SubCommand!deployCmd cmd;
}

// verified behaviors:
Program p;
assert(CLI!Program.parseArgs(p, ["deployCmd", "buildCmd", "--flag", "F", "--verbose", "V"]));
// p.verbose == "V"; p.cmd set to deployCmd; p.cmd's .what set to buildCmd

assert(!CLI!Program.parseArgs(p, ["deployCmd", "nope"]));   // unknown nested name

// three levels: level1 level2 level3 --deep D  parses fine
```

Semantics (from docs + verified):

- Once a subcommand is selected, it CANNOT be replaced: after it, only
  subcommands of the SELECTED command are recognized. Names of subcommands of
  parent commands are treated as regular values (consumed by an argument that
  still accepts values) or reported as unrecognized.
- Named arguments of parent commands ARE still recognized after a subcommand
  (at any depth: the whole selected command stack stays active).
- The default subcommand is also selected when the command line contains any
  of its arguments or subcommands; from that point it behaves like an
  explicitly selected subcommand.

## Subcommand names and aliases — @Command UDA

Default name = type name verbatim (so `struct deployCmd` is invoked as
`deployCmd`; prefer lowercase type names or set names explicitly).

```d
@(Command("minimum", "min"))     // first name is primary; all are accepted
struct MinCmd { ... }

@(Command("maximum", "max")
 .Usage("%(PROG) [<number>...]")
 .Description("Print the maximal number across provided")
 .ShortDescription("Print the maximum"))
struct MaxCmd { ... }
```

For the TOP-LEVEL command, `@Command("MYPROG")` sets the program name shown
on the help screen (defaults to `Runtime.args[0]`); `Usage`/`Description`/
`Epilog` also apply (see config-help-styling.md). `%(PROG)` inside a custom
`Usage` is replaced by argv[0] (top level) or by the full command stack
(subcommands).

## Required subcommand

By default a subcommand may be omitted. `Config.requireSubCommand = true`
makes parsing fail when a command that has subcommands got none:

```
Error: Subcommand is required: cmd1, cmd2
```

- A command with a default subcommand is never affected (it always has one).
- An individual subcommand MEMBER can opt out with `@Optional`:

```d
struct T
{
    @Optional
    SubCommand!(cmd1, cmd2, cmd3) cmd;   // omittable even though required by config
}
enum Config cfg = { requireSubCommand: true };
```

`@Optional` has no effect unless `Config.requireSubCommand` is set.

## Default subcommand

```d
struct T
{
    int[] n;
    SubCommand!(min, max, Default!sum) cmd;   // sum is default
}
enum Config config = { variadicNamedArgument: true };

// verified:
assert(CLI!(config, T).parseArgs(t, ["-n", "7", "8", "9"]));
// => sum chosen (default), n == [7,8,9]
assert(CLI!(config, T).parseArgs(t, ["max", "-n", "4", "5", "6"]));
// => max chosen explicitly
```

The default is shown as `sum (default)` in the parent's "Available commands"
help section.

## Enumerating subcommands in the CLI mixin

`CLI!(c1, c2, c3).main!newMain` wraps the command types into
`SubCommand!COMMANDS` internally; `newMain` is called with the selected
command (see setup-and-quickstart.md for the overloads pattern). This form
only supports overriding `main` — for anything fancier (common arguments,
`@Command` metadata, nesting control) declare your own struct with a
`SubCommand!` member and use `CLI!YourStruct.main!newMain`.
