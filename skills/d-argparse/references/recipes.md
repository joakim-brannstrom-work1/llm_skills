# Recipes — complete programs

All recipes below were compiled and run against the library (2.x line) with
LDC 1.43/DUB 1.42 unless noted otherwise. Setup (dub.json) is in
setup-and-quickstart.md.

## 1. Minimal CLI (verified)

```d
import argparse;

struct Options
{
    string name;     // --name VALUE
    int number;      // --number VALUE
}

mixin CLI!Options.main!((args)
{
    import std.stdio: writeln;
    writeln("hello ", args.name, " ", args.number);
    return 0;
});
```

```sh
./app --name World --number 42     # hello World 42
./app -h
# Usage: app [--name NAME] [--number NUMBER] [-h]
#
# Optional arguments:
#   --name NAME
#   --number NUMBER
#   -h, --help    Show this help message and exit
```

## 2. Single command with the full UDA toolkit (verified)

```d
import argparse;

struct Example
{
    // Positional arguments are required by default
    @PositionalArgument(0)
    string name;

    // Named arguments can be attributed in bulk (parentheses optional)
    @NamedArgument
    {
        int number;                          // --number
        bool boolean;                        // --boolean / --no-boolean
        void boolean2(bool value) {}         // --boolean2 callback flag
        string unused = "some default value";// --unused with default
    }

    enum Enum { unset, foo, boo }            // --choice {unset,foo,boo}
    @NamedArgument
    Enum choice;

    @NamedArgument("apple", "appl")          // --apple, --appl
    int apple;

    @NamedArgument("b", "banana", "ban")     // -b, --banana, --ban
    int banana;
}

mixin CLI!Example.main!((args)
{
    import std.stdio: writeln;
    args.writeln;
    return 0;
});
```

## 3. Types, arity, restrictions — assert-based feature tour (verified)

Compile-and-run style checks in `unittest` blocks (all verified: the whole
set passes `dub test` — it doubles as a feature tour of the library):

```d
import argparse;

// --- numbers/strings/enums/arrays/AAs/counters/callbacks ---
// Rule 13 in action: annotated members become arguments; the callback
// storage (a_, b_, c_) is deliberately left UN-annotated.
struct Types
{
    @NamedArgument int i;              // -i 5   (single char => short name only)
    @NamedArgument uint u;             // -u 8
    @NamedArgument double f;           // -f 12.345
    @NamedArgument string s;           // -s sss
    enum Fruit { apple, pear }
    @NamedArgument Fruit fruit;        // --fruit pear
    @NamedArgument int[] flat;         // --flat=1,2,3 --flat 4,5 => [1,2,3,4,5]
    @NamedArgument int[][] grouped;    // --grouped=1,2 --grouped 3 => [[1,2],[3]]
    @NamedArgument int[string] kv;     // --kv=foo=3,boo=7 => ["foo":3,"boo":7]
    @(NamedArgument.Counter) int v;    // -v -v -v => 3
    int a_; string[] b_; string[][] c_;
    @NamedArgument
    {
        void cbA() { a_++; }
        void cbB(string x) { b_ ~= x; }
        void cbC(string[] x) { c_ ~= x; }
    }
}

unittest
{
    Types t;
    assert(CLI!Types.parseArgs(t,
        ["-i","-5","-u","8","-f","12.345","-s","sss",
         "--fruit","pear","--flat=1,2,3","--flat","4,5","--grouped=1,2","--grouped","3",
         "--kv=foo=3,boo=7","-v","-v","-v",
         "--cbA","--cbB","1","--cbC","q,w"]));
    assert(t.i == -5 && t.fruit == Types.Fruit.pear);
    assert(t.flat == [1,2,3,4,5] && t.grouped == [[1,2],[3]]);
    assert(t.kv == ["foo":3,"boo":7] && t.v == 3);
    assert(t.a_ == 1 && t.b_ == ["1"] && t.c_ == [["q","w"]]);
}

// --- arity + no-value arguments ---
struct Arity
{
    @(NamedArgument.NumberOfValues(1,3)) int[] a;
    @(NamedArgument.NumberOfValues(2))   int[] b;
    @(NamedArgument.AllowNoValue(10))    int c;   // -c    => 10
    @(NamedArgument.ForceNoValue(20))    int d;   // -d    => 20
}

unittest
{
    Arity x;
    assert(CLI!Arity.parseArgs(x, ["-a","1","-a","2","-a","3","-b","4","-b","5","-c","-d"]));
    assert(x.a == [1,2,3] && x.b == [4,5] && x.c == 10 && x.d == 20);
}

// --- required/optional + env fallback ---
struct ReqOpt
{
    @(PositionalArgument(0, "a").Optional) string a = "not set";
    @(NamedArgument.Required)              int b;
    @(NamedArgument.EnvFallback("USER"))   string user;
}

unittest
{
    ReqOpt r;
    assert(CLI!ReqOpt.parseArgs(r, ["-b","4"]));
    assert(r.b == 4);   // do NOT compare whole struct: user may come from $USER
}

// --- restrictions ---
struct Exclusive
{
    @(MutuallyExclusive.Required) { string a; string b; }  // exactly one
}
struct Together
{
    @(RequiredTogether()) { string a; string b; }          // both or none
}

unittest
{
    Exclusive e;
    assert(CLI!Exclusive.parseArgs(e, ["-a","x"]));
    assert(!CLI!Exclusive.parseArgs(e, ["-a","x","-b","y"]));
    assert(!CLI!Exclusive.parseArgs(e, []));

    Together g;
    assert(CLI!Together.parseArgs(g, ["-a","x","-b","y"]));
    assert(CLI!Together.parseArgs(g, []));
    assert(!CLI!Together.parseArgs(g, ["-a","x"]));
}

// --- customization pipeline ---
struct Custom
{
    @(NamedArgument
     .PreValidation((string s) { return s.length > 1 && s[0] == (char)("!"[0]); })
     .Parse        ((string s) { return cast(char) s[1]; })
     .Validation   ((char v) { return v >= (char)("0"[0]) && v <= (char)("9"[0]); })
     .Action       ((ref int a, char v) { a = v - (char)("0"[0]); })
    )
    int a;
}

unittest
{
    Custom c;
    assert(CLI!Custom.parseArgs(c, ["-a","!4"]));
    assert(c.a == 4);
}
```

## 4. Git-like tool with NESTED subcommands (verified: compiles, runs, help works)

```d
import argparse;
import std.stdio;

// ---- leaf commands ----

@(Command("add", "a").ShortDescription("Add files"))
struct Add
{
    @(PositionalArgument("files").MinNumberOfValues(1))
    string[] files;
    @(NamedArgument("all").Description("Add all files"))
    bool all;
}

@(Command("commit", "ci").ShortDescription("Record changes"))
struct Commit
{
    @(NamedArgument("m", "message").Required.Description("Commit message"))
    string message;
    @(NamedArgument("allow-empty").Description("Allow empty commit"))
    bool allowEmpty;
}

// ---- intermediate command with its own subcommands ----

@(Command("remote").Description("Manage remotes"))
struct Remote
{
    @(Command("add", "ad"))
    struct AddRemote
    {
        @PositionalArgument string name;
        @PositionalArgument string url;
    }
    @(Command("remove", "rm"))
    struct RemoveRemote
    {
        @PositionalArgument string name;
    }

    SubCommand!(AddRemote, RemoveRemote) cmd;   // NESTED subcommands
}

// ---- top-level ----

@(Command("mygit")
 .Description("A tiny git-like tool demonstrating nested subcommands")
 .Epilog("Examples:\n  mygit add file1 file2\n  mygit remote add origin https://example.com/repo.git\n  mygit remote add origin URL  (nested!)"))
struct Program
{
    @(NamedArgument("v", "verbose").Description("Chatty output"))
    bool verbose;

    SubCommand!(Add, Commit, Remote) cmd;
}

int main_(Program prog)
{
    if(prog.verbose) writeln("verbose mode");

    prog.cmd.matchCmd!(
        (Add a)
        {
            writeln("add: ", a.files, " all=", a.all);
        },
        (Commit c)
        {
            writeln("commit: ", c.message, " allowEmpty=", c.allowEmpty);
        },
        (Remote r)
        {
            r.cmd.matchCmd!(
                (Remote.AddRemote ar) { writeln("remote add: ", ar.name, " ", ar.url); },
                (Remote.RemoveRemote rr) { writeln("remote remove: ", rr.name); }
            );
        }
    );
    return 0;
}

mixin CLI!Program.main!main_;
```

Verified runs:

```sh
./mygit add file1 file2                 # add: [["file1","file2"]] all=false
./mygit remote add origin URL           # remote add: origin URL   (nested)
./mygit remote rm origin                # remote remove: origin
./mygit commit -m "msg"                 # commit: msg allowEmpty=false
./mygit --verbose add .                 # verbose mode + add
./mygit -h                              # top-level help with "Available commands"
./mygit remote -h                       # nested help
```

Notes:

- Nested structs (`Remote.AddRemote`) are fine as subcommand types; their
  command names come from `@Command` on the nested struct.
- `matchCmd` handlers must cover every type at every level.
- Parent named arguments (`--verbose`) are recognized before AND after
  subcommand names.

## 5. Shell completer (verified)

App source (`source/app.d`) — single source for app and completer:

```d
import argparse;

struct build { string target; }
struct run {}

struct Program
{
    string config;
    SubCommand!(build, run) cmd;
}

mixin CLI!Program.main!((prog)
{
    version(argparse_completion)
    {
        static assert(false);   // never used in the completer build
    }
    // normal app logic here
});
```

Completer package (`completer/dub.json`):

```json
{
  "name": "myapp-completer",
  "targetType": "executable",
  "sourcePaths": ["../source"],
  "versions": ["argparse_completion"],
  "dependencies": { "argparse": { "path": "../../argparse" } }
}
```

Build both with different output files; then:

```sh
./myapp-completer init --bash --commandName myapp   # prints setup script
source <(./myapp-completer init --bash --commandName myapp)
# tab-completion now works for myapp in bash
./myapp-completer --bash -- ""        # lists --config, --help, -h, build, run
```

Alternatively use a separate completer module with
`mixin CLI!Program.mainComplete;` (imports only the command structs).

## 6. Custom Config: error handling + usage-on-error + custom help printer (verified pattern)

```d
import argparse;

static class BoxedHelpPrinter : DefaultHelpPrinter
{
    this(const Config config, Style style, void delegate(string) sink)
    { super(config, style, sink); }

    override string formatArgumentUsage(in ArgumentHelpInfo helpInfo, bool usageString)
    {
        return "[" ~ super.formatArgumentUsage(helpInfo, usageString) ~ "]";
    }
}

enum Config cfg =
{
    stylingMode: Config.StylingMode.off,
    helpOnError: Config.HelpOnError.usage,     // print "Usage: ..." on error
    errorHandler: (string msg) nothrow         // must be nothrow, no captures
    {
        import std.stdio: stderr;
        try stderr.writeln("myapp error: ", msg);
        catch(Exception e) { throw new Error(e.msg); }
    },
    helpPrinterFactory: (config, style, sink) => new BoxedHelpPrinter(config, style, sink),
    errorExitCode: 2
};

struct T
{
    @(NamedArgument.Required) string a;
}

int main(string[] argv)
{
    T t;
    auto res = CLI!(cfg, T).parseArgs(t, argv[1..$]);
    return res.exitCode;   // 2 on parse errors
}
```

Verified behavior + a styling quirk: with `stylingMode: off` the usage line
printed on error has no ANSI codes, BUT the argument list embedded in
"The following argument(s) required" errors is rendered by the help printer
with `config.styling` unconditionally (restriction.d's
`missingRequiredArgumentsError` passes `config.styling`, ignoring
`stylingMode`), so colors can still leak into that error text. To disable
colors completely, set `styling: Style.None` in the Config as well.

## 7. Testing a CLI without a main (verified)

```d
import argparse;

struct T { string a; }

void main()
{
    // strict parsing
    T t1;
    assert(CLI!T.parseArgs(t1, ["-a", "A"]));
    assert(t1 == T("A"));
    assert(!CLI!T.parseArgs(t1, ["-a", "A", "-b"]));   // unknown arg

    // partial parsing: unknown args are returned, not an error
    auto args = ["-a", "A", "-c", "C"];
    T t2;
    assert(CLI!T.parseKnownArgs(t2, args));
    assert(t2 == T("A"));
    assert(args == ["-c", "C"]);                        // ref overload
}
```

Also useful:

- `Result` gives `.isSuccess/.isError/.isHelpWanted/.exitCode`; cast to bool.
- `-h` in `parseArgs` returns a help-wanted result (not an error) and prints
  the help screen; with `Config.addHelpArgument: false`, `-h` becomes a
  regular (unknown) argument.
- Free function `printHelp!(cfg, T)((s) => write(s));` prints the help
  screen on demand (also for subcommand stacks:
  `printHelp!(cfg, Program, Sub, SubSub)(sink)`).
