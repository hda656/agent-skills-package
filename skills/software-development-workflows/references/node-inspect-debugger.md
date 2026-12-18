# Node.js Inspect Debugger

Drive Node's built-in V8 inspector programmatically — breakpoints, step in/over/out, call-stack walking, scope dumps, and expression evaluation in the paused frame. Use this when `console.log` isn't enough.

## When to use

- A Node test fails and you need to see intermediate state
- A TUI or CLI app crashes/wrong behavior and you need to inspect state
- You need to inspect a value in a closure that `console.log` can't reach without patching
- Performance: attach to a running process for a CPU profile or heap snapshot

**Don't use for:** things `console.log` solves in under a minute.

## `node inspect` REPL

Launch paused on first line:
```bash
node inspect path/to/script.js
node --inspect-brk $(which tsx) path/to/script.ts   # TypeScript via tsx
```

The `debug>` prompt accepts:
| Command | Action |
|---|---|
| `c` / `cont` | continue |
| `n` / `next` | step over |
| `s` / `step` | step into |
| `o` / `out` | step out |
| `pause` | pause running code |
| `sb('file.js', 42)` | set breakpoint at file.js:42 |
| `sb(42)` | break at line 42 of current file |
| `sb('functionName')` | break when function is called |
| `cb('file.js', 42)` | clear breakpoint |
| `breakpoints` | list all breakpoints |
| `bt` | backtrace (call stack) |
| `list(5)` | show 5 lines of source around current position |
| `watch('expr')` | evaluate expr on every pause |
| `repl` | drop into REPL in current scope (Ctrl+C to exit) |
| `exec expr` | evaluate expression once |
| `restart` | restart script |
| `.exit` | quit debugger |

## Attaching to a running process

```bash
# 1. SIGUSR1 enables inspector on an existing process
kill -SIGUSR1 <pid>

# 2. Attach
node inspect -p <pid>
# or by URL
node inspect ws://127.0.0.1:9229/<uuid>
```

## One-shot recipes

**"Why is this variable undefined at line X?"**
```bash
node --inspect-brk script.js &
node inspect -p $!
# debug> sb('script.js', X) ; cont ; repl ; myVariable
```

**"What's the call path into this function?"**
```bash
# debug> sb('suspectFn') ; cont ; bt
```

**"This async chain hangs — where?"**
```bash
# Start with --inspect (no -brk), let it run to the hang, then:
# debug> pause ; bt  → shows the stuck frame
```

## Verification checklist

- [ ] `curl -s http://127.0.0.1:9229/json/list` returns exactly the target
- [ ] First breakpoint actually hits (if not, missing `--inspect-brk` or attached too late)
- [ ] Source listing at pause shows the right file

## Common pitfalls

1. **Wrong line numbers in TS source** — breakpoints hit emitted JS, not `.ts`. Break in `dist/*.js` or use sourcemaps with CDP clients.
2. **`--inspect` vs `--inspect-brk`** — `--inspect` doesn't pause; your script races past. Use `--inspect-brk` when you need to set breakpoints before code runs.
3. **Port collisions** — default 9229. Pass `--inspect=0` (random port) and read actual URL from `/json/list`.
4. **Background kills** — Ctrl+C of `node inspect` leaves the target paused. `cont` first or `kill` it.
