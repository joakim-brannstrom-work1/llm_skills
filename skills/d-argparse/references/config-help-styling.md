# Config, help generation, error handling, styling

## Config — every field (defaults shown)

`Config` is a compile-time struct; pass it as the first template argument:
`enum Config cfg = { ... }; CLI!(cfg, T)`.

```d
struct Config
{
    char assignChar = '=';                 // -a=5, --boo=foo
    char assignKeyValueChar = '=';         // key=value inside AA values: -a=A:1
    char valueSep = ',';                   // -a=1,2,3

    string shortNamePrefix = "-";
    string longNamePrefix  = "--";
    string endOfNamedArgs  = "--";         // "" disables the terminator

    bool caseSensitiveShortName  = true;
    bool caseSensitiveLongName   = true;
    bool caseSensitiveSubCommand = true;
    void caseSensitive(bool value);        // helper: sets all three

    bool bundling = false;                 // -abc == -a -b -c (single-char args)
    bool variadicNamedArgument = false;    // -a v1 v2 (one value per occurrence
                                           // otherwise, POSIX-style)
    bool requireSubCommand = false;        // fail when a command with
                                           // subcommands got none
    bool addHelpArgument = true;           // add -h/--help

    enum HelpOnError { none, usage, full }
    HelpOnError helpOnError = HelpOnError.none;

    Style styling = Style.Default;         // help/error text styling
    enum StylingMode { autodetect, on, off }
    StylingMode stylingMode = StylingMode.autodetect;

    HelpPrinter function(const Config config, Style style,
                         void delegate(string) sink) helpPrinterFactory;
                                           // null => DefaultHelpPrinter

    void function(string s) nothrow errorHandler;  // null => print to stderr

    int errorExitCode = 1;                 // exit code on parse error
}
```

Verified per-field behaviors (all from the library's own snippets):

```d
// assignChar
enum Config cfg = { assignChar: ':' };
// ["-a:1","-a:2","-a:3"] for string[] a  => ["1","2","3"]

// assignKeyValueChar
enum Config cfg = { assignKeyValueChar: ':' };
// ["-a=A:1","-a=B:2,C:3"] for int[string] a => ["A":1,"B":2,"C":3]

// valueSep
enum Config cfg = { valueSep: ':' };
// ["-a=1:2:3","-a","4"] for string[] a => ["1","2","3","4"]

// prefixes
enum Config cfg = { shortNamePrefix: "+", longNamePrefix: "==" };
// ["+a","foo","==baz","BAZZ"] => T("foo","BAZZ")

// case sensitivity
enum Config cfg = { caseSensitiveShortName: false, caseSensitiveLongName: false };
// ["--param","1","--PARAM","2","--PaRaM","3","-s","a","-S","b"] all accepted

// bundling
enum Config cfg = { bundling: true };
// ["-ab"] => T(true,true); ["-abc=foo"] => T(true,true,"foo");
// ["-a","-bc=foo"] and ["-a","-bcfoo"] => T(true,true,"foo")

// variadicNamedArgument
enum Config config = { variadicNamedArgument: true };
// ["-a","1","2","3"] for int[] a => [1,2,3]

// requireSubCommand
enum Config cfg = { requireSubCommand: true };
// [] fails; ["cmd1"] selects cmd1

// addHelpArgument: with addHelpArgument:false, "-h" is a normal unknown arg
// (unrecognized in strict parseArgs, collected by parseKnownArgs)
```

### helpOnError

What is printed to stderr IN FRONT OF the error message (independent of
`errorHandler`, which receives only the message):

- `none` (default): nothing, only `Error: <message>`;
- `usage`: the usage line, e.g. `Usage: prog sub --req REQ [-h]`;
- `full`: the whole help screen.

Both render through `Config.helpPrinterFactory` when set. The output belongs
to the command being parsed (a subcommand error shows the subcommand's usage).

### errorHandler

```d
enum Config cfg = {
    errorHandler: (text) {
        try {
            import std.stdio : stderr;
            stderr.writeln("Detected an error: ", text);
        } catch(Exception e) { throw new Error(e.msg); }
    }
};
```

Must be `nothrow`; called once per error message (parsing can detect several).
Default: print to stderr. Replaces the default printing entirely.

## Help generation

### Command-level (top-level command AND subcommands) — `Command` UDA

```d
@(Command("MYPROG")                 // program name (top level) or subcommand names+aliases
 .Usage("%(PROG) [<parameters>...]") // custom usage; %(PROG) => prog name or command stack
 .Description("long description")    // shown between usage and arguments
 .ShortDescription("brief")          // subcommands only: "Available commands" list
 .Epilog("extra info")               // printed after the argument list
)
struct T { ... }
```

`Usage`/`Description`/`ShortDescription`/`Epilog` take `string` OR
`string function()` (for values not known at compile time). Subcommand name
defaults to the type name; `@Command("minimum","min")` lists all accepted
names. Default subcommand shows as `name (default)`.
**Help-screen layout (verified)** — top level prints
`Usage: mygit [-v] [-h] <command> [<args>]`, then the description, then an
`Available commands:` list showing ALL aliases (`add,a`, `commit,ci`), then
`Required arguments:` / `Optional arguments:` sections, then the epilog.
Boolean flags are rendered in negatable form: `-v, --[no-]verbose`. Subcommand
help shows the whole command stack in the usage line
(`Usage: mygit remote [-h] <command> [<args>]`) AND lists the parent command's
arguments too (they stay usable after a subcommand is selected).

### Argument-level — chainable on PositionalArgument/NamedArgument

```d
.Description("text" | string function())  // shown next to the argument
.Hidden(bool hide = true)                 // hide from help AND shell completion
.Placeholder("VALUE")                     // custom value placeholder in help
.PrintDefaultValueInHelp(bool print = true)
.PrintDefaultValueInHelp(Nullable!string function() value)
                                           // null => print nothing; runtime values OK
                                           // (import std.typecons: Nullable)
```

Default-value printing rules: an optional argument's default is printed
automatically only if the type is `enum` or the member initializer differs
from the type's init value; required arguments never print it; the value is
printed in command-line format (arrays comma-separated, AAs as
`k=v,k=v`). If the default can't be converted to string at compile time it is
not printed (`PrintDefaultValueInHelp(true)` would then be a compile error —
use the function form instead).

Verified example producing:

```
Optional arguments:
  --config CONFIG       path to config file (default: /etc/app.conf)
  --mode {fast,slow}    mode to use (default: fast)
  --tags TAGS ...       tags to filter by
  --threads THREADS     number of threads (default: number of CPUs)
  --output OUTPUT       output file
  -h, --help            Show this help message and exit
```

```d
struct T
{
    enum Mode { fast, slow }
    @(NamedArgument.Description("path to config file"))
    string config = "/etc/app.conf";
    @(NamedArgument.Description("mode to use"))
    Mode mode;
    @(NamedArgument.Description("tags to filter by"))
    string[] tags;
    @(NamedArgument.Description("number of threads")
     .PrintDefaultValueInHelp(() => Nullable!string("number of CPUs")))
    int threads;
    @(NamedArgument.Description("output file").PrintDefaultValueInHelp(false))
    string output = "out.txt";
}
```

### Argument groups — `ArgumentGroup` UDA

Groups arguments on the help screen (they parse like normal arguments):

```d
@(ArgumentGroup("group1").Description("group1 description"))
{
    @NamedArgument { string a; string b; }
    @PositionalArgument string p;
}

@(ArgumentGroup("group2"))
@NamedArgument
{
    string c;
    string d;
}
```

By default the help screen has "Required arguments"/"Optional arguments"
groups; user groups are added around them.

## Custom help printers

`Config.helpPrinterFactory` creates the renderer used EVERYWHERE help is
formatted (help screen, usage-on-error, argument lists in error messages).
It must be a plain function POINTER (Config is compile-time; no captures):

```d
static class MyHelpPrinter : DefaultHelpPrinter
{
    this(const Config config, Style style, void delegate(string) sink)
    { super(config, style, sink); }

    override string formatArgumentUsage(in ArgumentHelpInfo helpInfo, bool usageString)
    {
        return "[" ~ super.formatArgumentUsage(helpInfo, usageString) ~ "]";
    }
}

enum Config cfg = {
    helpPrinterFactory: (config, style, sink) => new MyHelpPrinter(config, style, sink)
};
```

`DefaultHelpPrinter` (derive from it; implements the `HelpPrinter` interface
with `printHelp`, `printUsage`, `printArgumentList`). Overridable building
blocks: `formatUsage`, `printUsage`, `formatArgumentUsage`,
`formatArgumentValue`, `formatArgumentDescription`, `formatArgumentList`,
`printArgumentList`, `createHelpScreen`, `createSubCommandGroup`,
`createArgumentsGroups`, `printHelp`, `printHelpScreen`, `printGroup`,
`printParameter`; static helper
`wrapText(sink, text, firstIndent, indent, maxLineLength = 80)` (like
`std.string.wrap` but preserves `\n`, ignores ANSI codes when measuring, and
streams via sink). Constructor: `this(const Config config, Style style,
void delegate(string) sink)`; members `config`, `style`, `sink`.

The `HelpPrinter` interface itself (what argparse calls):
`void printHelp(const CommandHelpInfo[] commands)`,
`void printUsage(const CommandHelpInfo[] commands)`,
`void printArgumentList(const ArgumentHelpInfo[] args)`.
The sink is fixed at construction (stdout for `-h`, stderr for usage-on-error).

Help data structs (public, for custom printers): `CommandHelpInfo` (name,
usage, description, epilog, arguments, requiredGroup, optionalGroup,
userGroups, subCommands; helpers `positionalArguments()`,
`namedArguments()`), `ArgumentHelpInfo` (shortNames, longNames, description,
placeholder, defaultValue `Nullable!string`, multipleOccurrence, optionalValue,
optionalArgument, positional, hidden, booleanFlag), `ArgumentGroupHelpInfo`,
`SubCommandHelpInfo`, `HelpScreen` (usage, description, epilog,
`Group[]` of `Parameter{name,description}`).

## ANSI coloring and styling

### argparse.ansi submodule (standalone)

```d
import argparse.ansi;

auto myStyle = enableStyle ? bold.italic.cyan.onRed : noStyle;
writeln(green("Hello "), myStyle("world!"));
```

- Font styles: `bold`, `italic`, `underline`.
- Foregrounds: `black red green yellow blue magenta cyan white lightGray
  darkGray lightRed lightGreen lightYellow lightBlue lightMagenta lightCyan`.
- Backgrounds: same names prefixed `on` (`onRed`, `onLightBlue`, ...).
- `noStyle` = "no styling" (handy as ternary fallback).
- Combine with `.`; each style is callable on a string: `red("text")`.

### Enable/disable

- `Config.stylingMode`: `on` (always), `off` (never), `autodetect` (default).
- Autodetection is per-stream (stdout for help, stderr for errors) with this
  order: `NO_COLOR != ""` → off; `CLICOLOR_FORCE != "0"` → on; `CLICOLOR == "0"`
  → off; `ConEmuANSI == "OFF"/"ON"` → off/on; `ANSICON` defined → on;
  Windows: TERM containing `cygwin`/starting with `xterm` or console VT
  processing available → on; Posix: `isatty` → on; else off.
- `Config.styling` (a `Style`) customizes per-element styles; defaults:
  `programName: bold`, `subcommandName: bold`, `argumentGroupTitle:
  bold.underline`, `argumentName: lightYellow`, `namedArgumentValue: italic`,
  `positionalArgumentValue: lightYellow`, `errorMessagePrefix: red`.
  `Style.None` = print as-is; `Style.Default` = the defaults above.

### --color argument for users — ansiStylingArgument

```d
struct T
{
    static auto color = ansiStylingArgument;   // adds --color argument
}
```

Adds `--color` accepting `always`/`auto`/`never` (no value = `always`).
The returned object casts to `bool` = "styling enabled for stdout"
(`auto` forces re-detection). Statics: `ansiStylingArgument.stdoutStyling`,
`.stderrStyling`. Verified: `--color` → true, `--color=always` → true,
`--color=never` → false.

Styling can be used inside custom help text:

```d
@(NamedArgument("red").Description(bold.underline("Colorize the output:") ~ " make everything " ~ red("red")))
bool red_;
```
