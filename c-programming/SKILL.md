---
name: c-programming
description: >-
  Write, edit, review, or refactor C source and headers, including C snippets
  and POSIX or Win32 code written in C. Apply house conventions for naming,
  interfaces, error handling, input validation, testing, and clang-format.
---

# C Programming Style

This is how C code is written here. The goal is code that is **explicit,
defensive, and boringly consistent**: every syscall is checked, every failure is
logged, every resource has exactly one cleanup path, and nothing surprises the
next reader. Match these conventions rather than reaching for generic idioms.
When a rule below has a reason attached, keep the reason in mind — it's usually
about making failure modes visible and cleanup uniform.

The examples throughout are C. Do not silently promote code to C++ idioms
(no `//`-only files, no `new`, no references, no `nullptr`, no templates). Plain
C, compilable as C.

## Formatting

Format changed C source and headers with `clang-format` before delivery. Run
the project's formatting script, harness, or build target when it provides one.
Use the project's formatter version and configuration. If the project has no
formatting entry point, run `clang-format` on the changed `.c` and `.h` files.
Review the resulting diff and run the project's format check when available.

The house style uses four-space indentation, a 120-column limit, and braces
around every control-flow body, including single-statement branches and loops.
Use these defaults when the project has no formatter configuration. Let
`clang-format` handle wrapping, whitespace, and include ordering.

## Naming

- Functions and variables: `snake_case` (`open_browser_connection`, `listen_fd`,
  `error_code`).
- Macros, constants, and error codes: `UPPER_SNAKE_CASE` (`PIPE_NAME`,
  `ERROR_SUCCESS`, `ERROR_MORE_DATA`).
- Name a size or length after the object it measures, such as `payload_size`
  for `payload`. Use named constants for protocol widths and compose sizes
  from those constants. Keep constants in the implementation file until
  another translation unit needs them. Group size constants separately from
  status codes.
- Test seams get a `_for_testing` suffix (`set_socket_path_for_testing`).

## Types

- `uint32_t` for status/return codes across the codebase's own functions.
- `size_t` for sizes and lengths; `ssize_t` for `read`/`write` returns.
- Use the platform's native type where the API dictates one (`DWORD`, `HANDLE`
  on Win32) rather than forcing a portable alias.
- Use `typedef struct` for project-defined interface types. Share one type
  when the operations use the same fields and invariants.

## Interfaces and implementation

- Keep call sites easy to read. Keep helpers private until callers outside the
  file need them, and remove unused parameters, functions, and status values.
- Declare locals close to first use, after any argument checks that can return
  first. Give distinct operations separate statements when that makes the
  sequence easier to follow, such as shifting an accumulator before merging
  the next byte.
- Work directly with caller-provided buffers when the API permits partial
  progress on failure. Stage updates when the API guarantees an unchanged
  result on failure. Keep borrowed pointers tied to storage that outlives their
  use. Copy to caller-owned storage when a result must survive a local buffer.

## Error handling

Two patterns, chosen by whether the function owns resources that need cleanup.

### With cleanup: single `goto done` label

When the function acquires resources (fds, handles, allocations), use one
`error_code` variable and one `done:` label. Initialize `error_code` to a
**non-success default**, flip it to `ERROR_SUCCESS` only at the end of the happy
path, and guard cleanup with `if (error_code)`:

```c
uint32_t open_browser_connection()
{
    DWORD error_code = ERROR_INTERNAL_ERROR;

    ...
    if (pipe_handle == INVALID_HANDLE_VALUE) {
        error_code = SafeGetLastError();
        installer_log("CreateNamedPipeW failed: %lu", error_code);
        goto done;
    }
    ...

    error_code = ERROR_SUCCESS;
done:
    if (error_code && pipe_handle != INVALID_HANDLE_VALUE) {
        CloseHandle(pipe_handle);
        pipe_handle = INVALID_HANDLE_VALUE;
    }
    if (sa.lpSecurityDescriptor) {
        LocalFree(sa.lpSecurityDescriptor);
    }
    return error_code;
}
```

Because the default is a failure code, forgetting to set it can never
accidentally report success. Cleanup runs only on the failure path and always
restores sentinels.

Prefer `goto done;` over a bare `return` inside these functions even when an
early return would technically work — uniformity matters more, so every exit
flows through the same label:

```c
if (error_code) {
    installer_log("Failed to get listen_fd");
    goto done;
}
```

Never leave commented-out code or a "rejected alternative" behind. If a line
isn't part of the program, delete it — version control remembers the history so
the source file doesn't have to.

### Without cleanup: early return

When there's nothing to release, don't invent a label — return early with a
specific error code, logging first:

```c
uint32_t get_argument_from_browser(char *argument, size_t argument_size)
{
    if (argument_size == 0) {
        return ERROR_MORE_DATA;
    }
    ...
    if (bytes_read >= argument_size) {
        installer_log("Failed to get argument: it is too long (%lu)", bytes_read);
        return ERROR_INVALID_PARAMETER;
    }
    ...
    return ERROR_SUCCESS;
}
```

## Defensive programming

Validate untrusted input and public API arguments at the boundary, before
using them or mutating state. Within trusted code, rely on caller invariants
already established by the contract or a prior check. Keep checks for real
failure modes, including insufficient capacity and arithmetic overflow.

File-scope statics are grouped together and initialized at declaration to a
safe sentinel, never left to implicit zero-init:

```c
static int conn_fd = -1;
static char socket_path[104] = "/var/run/chromium-gost-updater.sock";
```

Check failure results from system and library calls. Log the failing function's
name and OS error detail (`strerror(errno)` on POSIX, the numeric code on Win32).
Terminate complete messages written directly to output streams with `\n`.

```c
if (bind(listen_fd, (struct sockaddr *)&addr, sizeof(addr)) < 0) {
    installer_log("bind failed on %s, reason: %s", socket_path, strerror(errno));
    error_code = ERROR_PIPE_NOT_CONNECTED;
    goto done;
}
```

**Retry on `EINTR`** in blocking I/O — an interrupted call is not a real failure:

```c
ssize_t n = read(conn_fd, &c, 1);
if (n < 0) {
    if (errno == EINTR) {
        continue;
    }
    installer_log("read failed, error: %s", strerror(errno));
    return ERROR_READ_FAULT;
}
```

**Loop over partial I/O** until the whole buffer is transferred; never assume one
`write` sends everything:

```c
while (remaining > 0) {
    ssize_t n = write(conn_fd, buf, remaining);
    if (n < 0) {
        if (errno == EINTR) {
            continue;
        }
        installer_log("write failed, error: %s", strerror(errno));
        error_code = ERROR_WRITE_FAULT;
        goto done;
    }
    if (n == 0) {
        installer_log("write returned 0, peer likely closed");
        error_code = ERROR_WRITE_FAULT;
        goto done;
    }
    buf += n;
    remaining -= n;
}
```

**Handle `n == 0` explicitly** — EOF or a closed peer is a distinct, logged
outcome, not a silent success.

**Reject malformed untrusted input.** Embedded NUL bytes in what should be text
are refused outright:

```c
if (memchr(argument, '\0', bytes_read) != NULL) {
    installer_log("Failed to get argument: embedded NULL in argument is not allowed");
    return ERROR_INVALID_DATA;
}
```

Check buffer capacity before access. After establishing that the position is
within capacity, compare the requested size with `capacity - position` to
avoid overflow in `position + size`. Reserve space for the terminator in
text buffers and write it explicitly.

```c
if (argument_size == 0 || pos >= argument_size - 1) {
    installer_log("Failed to get argument: more data is in the socket: %zu", argument_size);
    return ERROR_MORE_DATA;
}
argument[pos] = c;
++pos;
...
argument[pos] = '\0';
```

**Zero-initialize structs** with `= { 0 }` so no field is left indeterminate:

```c
struct sockaddr_un addr = { 0 };
SECURITY_ATTRIBUTES sa = { 0 };
```

**Reset a descriptor/handle to its sentinel immediately after closing**, and
guard operations against the sentinel so double-close and use-after-close are
impossible:

```c
uint32_t close_browser_connection()
{
    if (conn_fd >= 0) {
        if (close(conn_fd) != 0) {
            installer_log("close failed, error: %s", strerror(errno));
            return ERROR_PIPE_NOT_CONNECTED;
        }
    }
    conn_fd = -1;
    return ERROR_SUCCESS;
}
```

**Copy strings with a bounded `strncpy` plus a forced terminator** — never a bare
`strcpy`:

```c
strncpy(addr.sun_path, socket_path, sizeof(addr.sun_path) - 1);
```
```c
void set_socket_path_for_testing(const char *new_socket_path)
{
    strncpy(socket_path, new_socket_path, sizeof(socket_path) - 1);
    socket_path[sizeof(socket_path) - 1] = '\0';
}
```

## Comments

Default to **no comments**. Clear names and simple control flow should carry the
meaning on their own. Treat the urge to write a comment as a signal that the code
itself is too hard to read: first try to fix that — extract a named helper,
rename a variable, simplify the condition — so the comment becomes unnecessary.

Only keep a comment when something is genuinely unintuitive and *cannot* be made
obvious by rewriting — a real protocol quirk, a hardware or OS wart, a
counter-intuitive workaround. Then keep it short and explain the *why*, never the
*what*. Never leave commented-out code.

## Platform branching

Split platform implementations with `#ifdef __APPLE__` / `#else` / `#endif`,
giving each variant its own full function body rather than peppering one function
with per-line branches. Use `#ifndef` for cleanup that only one platform needs:

```c
#ifndef __APPLE__
    unlink(socket_path);
#endif
```

## Build and tests

- In CMake, set shared compiler options and target defaults at the scope where
  all intended targets inherit them. Use per-target settings for exceptions.
- Use the project's shared test runner and reuse its assertion helpers. Give
  distinct behaviors separate test cases, and move setup shared by every
  iteration out of loops when it can be reused safely.
- Exercise valid calls, reachable boundary cases, and failures the API promises
  to handle. Keep representative coverage consistent across related types.
  Check relevant output values and cursor state after both success and failure.
- When a test needs to control file-scope state, expose a small
  `set_*_for_testing` setter and apply the production validation and copy rules.

## Quick checklist

- [ ] Run the project's `clang-format` entry point on changed C files, or run the formatter directly when needed.
- [ ] `snake_case` functions/variables, `UPPER_SNAKE_CASE` macros/constants, `_for_testing` suffix on test seams.
- [ ] No comments unless truly unavoidable; no commented-out code.
- [ ] Check and log syscall and library failures.
- [ ] Resource-owning functions use the `goto done` single-label pattern with a non-success default `error_code`.
- [ ] `EINTR` retried; partial I/O looped; `n == 0` handled.
- [ ] Validate external input, check remaining capacity, and terminate text buffers explicitly.
- [ ] Structs `= { 0 }`-initialized; fds/handles reset to sentinels after close; file-scope statics initialized to a safe sentinel.
- [ ] `strncpy` + forced terminator instead of `strcpy`.
