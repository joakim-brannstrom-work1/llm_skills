# Documentation Comments — Language Conventions

A documentation comment (doc comment) on a function, method, type, module or
field is the **API contract**. Write it for a developer who will *use* the
code, not for the compiler or for someone reading the body.

## What a doc comment says

- **Purpose first**: one summary sentence saying what the thing does
  ("Gracefully shuts down the MCP client.").
- **Parameters** whose meaning is not obvious from the name. Skip the rest.
- **Returns**: what the caller gets, including failure values.
- **Failures and guarantees**: throws, error results, no-op cases,
  thread-safety, ownership, idempotence.

Parameters and returns go in the language's own section syntax (below), never
mixed into prose.

## What a doc comment does not say

- **No implementation narration**: the body's steps ("close the transport,
  fail the pending calls, wait in 10 ms slices, kill and reap the child, run
  the single finish path ...") are not the API. Compress to the contract, or
  drop the doc comment when the summary says it all.
- **No signature restatement**: `/// Not nothrow: ...` adds nothing when the
  declaration already shows it.
- **No other function's internals**: "executeFunc's try/catch is the backstop"
  belongs to executeFunc, not to this doc.
- **No step lists**: a tick handler's per-state walkthrough is the switch
  statement written out in words.

Implementation detail stays in the body as a plain comment only when it
explains a non-obvious hazard (an fd double-close, a library workaround, an
ordering invariant). Private helpers get a one-line purpose; document their
parameters only when a name is ambiguous.

## D (ddoc)

Forms: `/** ... */` for multi-section docs, `///` for one-liners, `/++ ... +/`
for nested ddoc blocks. Mechanics (association, special sections): `ddoc.md`.

For a function with parameters or a return value:

```d
/** Model tool call entry point.
 * Params:
 *   tool is the model-facing name this connection registered.
 * Returns: a promise the tick delivers when the response arrives; a
 * non-ready connection fails immediately as not connected, and a closed
 * connection fails with "connection closed".
 */
RequestResult!ToolCallResult callMcpTool(string tool, JSONValue args) {
```

- `Params:` entries read `name is description`, one per line, indented under
  the section. Out params (`out int readFd`) are described the same way:
  "readFd receives the duplicated read fd."
- `Returns:` sits on its own line; a return-only doc may stay a one-liner
  (`/// Returns: true when the child has exited.`) without a block.
- Some files use `name = description` under `/// Params:` - match the file.
- `Throws:` names failures; `Example:`/`Examples:` sections are compiled tests
  (do not change what they verify); `Copyright:`/`License:`/`Authors:` kept.

## Python

A docstring (PEP 257) is the first statement of the module, class or
function. One summary sentence in the imperative mood ending with a period,
then a blank line and Google-style sections (match the file's existing style;
Sphinx `:param:` / `:returns:` / `:raises:` is the alternative):

```python
def connect(server: str, timeout: float = 60.0) -> Connection:
    """Connect to one MCP server over stdio.

    Args:
        server: The mcpServers key naming the server.
        timeout: Handshake and call deadline in seconds.

    Returns:
        The open connection.

    Raises:
        ConnectionError: The handshake failed or timed out.
    """
```

## Other languages

- TypeScript / JavaScript (JSDoc): `@param`, `@returns`, `@throws`.
- Rust: `///` doc comments with `# Arguments`, `# Returns`, `# Errors`
  sections; `//!` for module docs.
- Go: a doc comment paragraph starting with the declared name; no parameter
  sections.
- C#: XML doc comments (`<summary>`, `<param>`, `<returns>`).
- C++: doxygen `@param`, `@return` - match the file's convention.

## Before / after

| Before (implementation narration) | After (contract) |
|-----------------------------------|------------------|
| `/// Graceful stop message handler (the owner's shutdown path): close the transport so the child sees stdin EOF, fail the pending calls, wait in 10 ms slices up to the shutdown budget, then kill and reap the child, run the single finish path and stop the actor.` | `/// Gracefully shuts down the MCP client.` |
| `/// Model tool call entry point: tool is the ... Returns a promise ...` (param and return in prose) | `/** ...` + `Params:` + `Returns:` sections (see the D example) |
| `/// ... Not nothrow: executeFunc's try/catch is the backstop.` | drop - the signature shows it; the rest is another function's internals |
| `/// Test seam: the repeating-tick interval currently armed in ms; 0 = no tick (request message; tests only).` | `/** Test seam (request message; tests only).` + `Returns: the armed repeating-tick interval in ms; 0 = no tick armed.` |
