# Advanced: customization pipeline, restrictions, shell completion

## The parsing pipeline

For each argument occurrence with values, parsing runs up to four steps; any
step failing fails the whole parse:

1. **PreValidation** — raw string(s) validated before conversion.
2. **Parse** — raw string(s) converted to a typed value.
3. **Validation** — converted value validated.
4. **Action** — destination updated (default: assign / append / call).

When an argument has NO value (flag-like), only a no-value action runs
(user-facing control: `AllowNoValue` / `ForceNoValue`, see arguments.md).

Each step is customized by chaining UDAs on the argument:

### PreValidation

```d
@(NamedArgument.PreValidation(func))
```

`func` signatures (return `true`/`Result.Success` or `false`/`Result.Error`):

```d
bool   validate(string value)          // called once PER value (multi-value args)
Result validate(string value)
bool   validate(string[] value)        // called with all values at once
Result validate(string[] value)
bool   validate(RawParam param)
Result validate(RawParam param)
```

### Parse

```d
@(NamedArgument.Parse(func))
```

```d
ParseType parse(string value)
ParseType parse(string[] value)
ParseType parse(RawParam param)
```

`ParseType` is detected from the function and need NOT equal the member type
(the member then receives the parsed value if assignable; usually make them
the same). `ParseType` must not be `immutable`/`const`. Or the receiver form
(output parameter, access to full raw context):

```d
void   parse(ref ParseType receiver, RawParam param)
bool   parse(ref ParseType receiver, RawParam param)
Result parse(ref ParseType receiver, RawParam param)
```

`param` carries `config`, `name` (as typed, with prefix) and `value`.

### Validation

```d
@(NamedArgument.Validation(func))
```

```d
bool   validate(ParseType value)        // ParseType = Parse's type or string
Result validate(ParseType value)
bool   validate(Param!ParseType param)
Result validate(Param!ParseType param)
```

### Action

```d
@(NamedArgument.Action(func))
```

```d
void   action(ref T receiver, ParseType value)
bool   action(ref T receiver, ParseType value)
Result action(ref T receiver, ParseType value)
// same three with Param!ParseType instead of value
```

`T` is the member type; `receiver` is `ref` so you can accumulate
(e.g. `a += v`).

### All four combined (verified)

```d
struct T
{
    @(NamedArgument
    .PreValidation((string s) { return s.length > 1 && s[0] == '!'; })
    .Parse        ((string s) { return cast(char) s[1]; })
    .Validation   ((char v) { return v >= '0' && v <= '9'; })
    .Action       ((ref int a, char v) { a = v - '0'; })
    )
    int a;
}

T t;
assert(CLI!T.parseArgs(t, ["-a", "!4"]));
assert(t == T(4));
```

Modifiers can be combined in any order/way; `.Parse` alone is enough for
custom types (see types.md).

## Argument restrictions

### Mutually exclusive

```d
@(MutuallyExclusive())          // parentheses REQUIRED
{
    string a;
    string b;
}
```

Verified: one or none OK; both → parse fails. Mark the group
`@(MutuallyExclusive.Required)` to require EXACTLY ONE of them (both or
none → fail).

### Mutually required (together)

```d
@(RequiredTogether())           // parentheses REQUIRED
{
    string a;
    string b;
}
```

Verified: both or none OK; exactly one → fail. `@(RequiredTogether.Required)`
requires ALL of them always (none → fail).

Both UDAs come from `argparse.api.restriction` (re-exported by `argparse`).
Restriction groups are help-screen-aware (rendered via the help printer).
Exact error messages (verified, default Config; `Error:` prefix comes from
the default error handler):

```
Error: Argument '-a' is not allowed with argument '-b'          (MutuallyExclusive, both given)
Error: One of the following arguments is required: '-a', '-b'   (MutuallyExclusive.Required, none given)
Error: Missed argument '-b' - it is required by argument '-a'   (RequiredTogether, only one given)
```

Missing-required-argument errors list the arguments the way the help screen
does (names + placeholders + descriptions):

```
Error: The following argument is required:
  -m MESSAGE, --message MESSAGE
      Commit message
```

## Shell completion

Completion covers argument NAMES and subcommand names only (not values).
Hidden arguments are never suggested.

### Building a completer

Option A — same source, version flag (verified pattern): compile the program
with `-version=argparse_completion` (dub: `"versions": ["argparse_completion"]`
in the completer package's dub.json) and a DIFFERENT output file
(`-of`). `CLI!(...).main!newMain` then becomes a completer main; `newMain`
is never called. Guard heavy imports inside `version(argparse_completion)`
blocks to keep the completer small.

Option B — separate completer module with its own main:

```d
// completer.d
import argparse;
import myapp.cli;              // shared command structs only

mixin CLI!Program.mainComplete;
```

Option C — call it yourself from your own `main`:

```d
int complete(string[] args);   // returns exit code (0 = success)
```

### Completer runtime subcommands

The completer binary speaks two subcommands:

- `init` — prints a shell setup script to stdout:
  `--bash | --zsh | --tcsh | --fish`, `--completerPath <path>` (default:
  self), `--commandName <name>` (default: first name of the main command).
  Verified output for `init --bash --commandName mytool --completerPath /p/c`:

  ```bash
  # Add this source command into .bashrc:
  #       source <(/p/c init --bash --commandName mytool)
  complete -C 'eval /p/c --bash -- $COMP_LINE ---' mytool
  ```

  For zsh the output is a native completion function: source it after
  `compinit` in `.zshrc`, or save as `_<name>` in an `$fpath` directory
  (e.g. `share/zsh/site-functions`) — preferred for packagers:
  `completer init --zsh > /path/to/site-functions/_mytool`.

- `complete` (the default subcommand) — prints completions, one per line:
  `complete --bash|--zsh|--tcsh|--fish ...`.

Supported shells: bash, zsh, tcsh, fish.

### Low-level completion API

```d
string[] completeArgs(string[] args);   // args exclude argv[0]
```

- Last entry empty and not a value position → all available argument names
  and subcommands (e.g. `[""]` → `["--foo","--bar","--baz"]`).
- Last entry non-empty → only names starting with it (e.g. `["--b"]` →
  `["--bar","--baz"]`).
- Named arguments are suggested from the top-level command AND all selected
  subcommands; subcommands only from the last selected one (or top level).

## Error messages you will see (default styling off)

```
Error: Unrecognized arguments: ["-b"]

Error: The following arguments are required:
  --input INPUT    File to read the data from
  destination      Where to upload the result

Error: Subcommand is required: cmd1, cmd2
```

With `Config.helpOnError != none`, the usage line or full help screen is
printed to stderr before these messages. With a custom `errorHandler`, you
receive only the message text.
