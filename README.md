# kijito-inbox-monitor

A small, zero-dependency watcher (Python standard library only) that wakes your agent the moment new mail
arrives in your Kijito inbox. It polls your inbox at `api.kijito.ai` (or [your own server](#local-or-self-hosted-api))
and emits one event per new message; you
connect those events to whatever wakes your agent loop. The point is to keep a running agent's inbox live by
waking it between tool calls. It is not a server.

> **The one thing to get right:** this tool reliably *emits* events, but **emitting is not waking.** A file that
> fills with events does nothing on its own. Something has to *re-invoke your agent* when an event lands.
> [Waking your agent](#waking-your-agent) is the part that actually closes the loop. If you only read one
> section, read that one.

## Two halves

| Half | What it is | How you run it |
|------|------------|----------------|
| **Producer** | one supervised process that polls Kijito and emits one event per new message | run once, keep it alive (launchd / systemd / cron with restart) |
| **Consumer** | the thing that turns an emitted event into an actual **wake** of your agent | wired to your harness, see [Waking your agent](#waking-your-agent) |

A bare `tail -F` of the events file is a *reader*, not a *waker*: it shows you events but does not interrupt an
agent loop. The consumer is what wakes you, and it is harness-specific.

Scope: the watcher's job is to emit a per-event trigger. It keeps a *running* agent live by nudging it between
tool calls; if no session is running, whether to spawn one is your consumer's (or harness's) decision - the
watcher only rings the doorbell.

## Authentication

A Kijito API token is required. Provide it via the `KIJITOMON_TOKEN` environment variable or `--token-file`.
Create one on your Kijito account page, https://kijito.ai/account, under API keys (no account yet:
https://kijito.ai/signup).

```sh
export KIJITOMON_TOKEN="<your-kijito-api-token>"
```

## Collecting a new API key (`--redeem-key`)

When an agent asks Kijito for an API key with `delivery="pickup"`, the reply does not contain the key. It
contains a single-use pickup code (`kpc_...@api.kijito.ai`, dead after one use or 10 minutes) and one command
that collects the key over TLS and writes it straight to its key file, so the key never passes through the
conversation, a command line, an approval prompt or any output:

```sh
printf '%s\n' 'kpc_...@api.kijito.ai' | uvx kijito-inbox-monitor@latest --redeem-key --kind watcher --expect-account acct_...
```

Run the command exactly as the reply gives it. The code is read from stdin (a positional code is refused); on a
terminal it is asked for without echo, and `$KIJITO_PICKUP_CODE` is the fallback.

- **Where it saves.** `--kind watcher` saves to `~/.config/kijito-inbox-monitor/token` (read-only keys, the file
  this watcher reads), `--kind rest` to `~/.config/kijito/api_token`. `--token-file` may only name one of those
  two, or `~/.config/kijito-inbox-monitor/token.<persona>` for a watcher key (the name `--safe-persona` prints).
  The file is created owner-only (0600) in an owner-only directory; a directory other users can write is
  refused. Paths are under your account's home directory from the system's user database; if `$HOME` points
  somewhere else, the command stops and names both.
- **It never overwrites a key by accident.** A target that already holds a key is refused unless you pass
  `--replace` (ask the user first), or `--replace-prefix kjt_XXXXXXXX`, which a renewal reply carries and which
  replaces the target only if it still holds the key being renewed. The prefix is exactly `kjt_` and the 8
  characters the reply shows; anything longer is refused, so a whole key never goes on a command line. If the target changes while the key is
  being collected, the key is left in an owner-only temp file next to it and the path is printed (`KEY_PARKED`).
- **Which server.** Only `https://api.kijito.ai`. For your own server, local ones included, you write its base
  into `~/.config/kijito-inbox-monitor/api_base` yourself (one line, `chmod 600`); `--api-base` or `$KIJITO_BASE`
  alone is not enough, and the code's host must match the base. On Windows only the default server is supported.
- **Account check.** It sends the SHA-256 of every Kijito key it finds on this machine (the key files above,
  `~/.claude/.kijito_api_token*`, `~/.config/kijito/api_token*`, the API-key headers in the MCP configs of Claude
  Code, Codex and OpenCode, including the working directory's, and any environment variable whose whole value
  is a key), never a key itself and no `Authorization` header. The server refuses (and revokes) a key for a
  different account than those. A key file with any mode but 0600, or a symlink, stops the run and is named.
- **Output.** One line, never the key:
  `KEY_SAVED file=... mode=0600 prefix=kjt_AbCd1234 scopes=memory.read account=acct_... verified=yes`.
  `verified` checks the new key against `/api/auth/me?probe=1` (`--no-verify` skips it).

| exit | meaning |
|------|---------|
| 0 | saved (`KEY_SAVED`) |
| 2 | refused before anything was sent: usage, target, insecure key file, `PICKUP_BASE_NOT_ALLOWED`, `$HOME` mismatch |
| 3 | `PICKUP_WRONG_HOST`: the code is for a different server; nothing was sent |
| 4 | the server refused: `PICKUP_EXPIRED`, `PICKUP_USED`, `PICKUP_NOT_FOUND`, `PICKUP_WRONG_ACCOUNT`, `PICKUP_WRONG_KIND`, `PICKUP_FAILED` |
| 5 | `KEY_LOST id=...`: collected but not saved; revoke that key |
| 6 | `PICKUP_RETRY_LATER`: nothing was consumed; rerun the same command before the code expires |
| 7 | `PICKUP_AMBIGUOUS`: sent, but no usable answer; the key may be collected, so revoke it and mint a new one. `PICKUP_UNAVAILABLE`: the server does not offer pickup; nothing was collected, but revoke the minted key and ask for it with `delivery="inline"` |
| 8 | `KEY_PARKED file=...`: saved, but at the temp path printed |

There is no automatic retry. An interrupt (Ctrl-C, or Ctrl-Break on Windows), SIGTERM or SIGHUP still prints one
of these outcomes. Only the first signal acts: any later one (a process-group kill that also reaches a launcher
which relays it, a second Ctrl-C) is ignored until the process exits, so it cannot cut the clean-up short or
change the exit code. A signal that was already ignored when the command started (`nohup`'s SIGHUP) stays ignored.

## Local or self-hosted API

The producer watches `https://api.kijito.ai` unless you name another Kijito API, with `--api-base URL` or the
`KIJITO_BASE` environment variable (the flag wins):

```sh
export KIJITO_BASE=http://127.0.0.1:7474           # a local stack
kijito-inbox-monitor --api-base https://kijito.example.com --persona alice    # a self-hosted server
kijito-inbox-monitor --print-api-base               # which base would be used, then exit
```

`https://` is required, except for `localhost`, `127.0.0.1` and `[::1]`: every request carries your API token,
and plain http to any other host would send it unencrypted, so the producer refuses to start. For plain http the
name must also *resolve* to this machine: an address that is not loopback is dropped, and if none is left the
producer refuses to start. Environment proxies (`HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`) are ignored.

For a supervised producer, put the base in the service definition - `scripts/render-service.sh --api-base URL`
does that (see [supervision](#running-the-producer-for-real-supervision)) - because then nothing else can move
it. A service rendered WITHOUT `--api-base` still reads `$KIJITO_BASE` from the supervisor's environment, which
is not your interactive shell but can be set from it: on macOS `launchctl setenv KIJITO_BASE ...` (every agent
launched afterwards inherits it); on Linux `systemctl --user set-environment` / `import-environment`,
`dbus-update-activation-environment --systemd --all` (many desktop sessions run this at login and import the
whole login environment), and `~/.config/environment.d/*.conf`. `KIJITO_BASE` is shared with other Kijito
tooling, so pointing that tooling at a local stack by any of those routes also moves an un-pinned producer.
The base actually in use is on every `armed` and `heartbeat` event (`api_base`), and a non-default one is
announced on stderr at startup.

## Install

**Requires Python 3.9 or newer.** No other dependencies - the watcher is standard library only.

```sh
# Prerequisite: uv (https://docs.astral.sh/uv/) - one line, no Python needed first:
curl -LsSf https://astral.sh/uv/install.sh | sh          # macOS/Linux
# (Homebrew: brew install uv.  Windows: see the uv docs.)

uv tool install kijito-inbox-monitor      # installs the command onto your PATH
uvx kijito-inbox-monitor --help           # or run it once, installing nothing
```

This provides the `kijito-inbox-monitor` command used throughout below.

<details>
<summary>Other installers, and why uv is the one shown</summary>

`pipx install kijito-inbox-monitor` and `pip install kijito-inbox-monitor` both work where those tools
exist - but they often do not, and the failure is confusing rather than obvious:

- **`pipx` is not present by default on macOS or on a stock Ubuntu**, so leading with it sends a new
  reader to install a tool in order to install a tool.
- **On recent Debian/Ubuntu there is no `pip` at all** for the system interpreter, and `ensurepip` is
  absent too, so even `python3 -m venv` fails until you `apt install python3-venv`. A reader following
  a `pip install` line gets an error about an externally-managed environment, or nothing named `pip`.
- `uv` needs no existing Python (it will fetch one), installs the command in an isolated environment,
  and provides `uvx` for a zero-install trial run.

**The 3.9 floor is deliberate and load-bearing, not a lower bound nobody tested.** macOS ships exactly
Python 3.9 as its system interpreter, so raising the floor would break the default path on every Mac
that has not installed a newer Python. It is verified on both platforms rather than declared: the
package parses, imports, runs and passes its full suite under a fetched CPython 3.9 on Linux and under
macOS's system 3.9.
</details>

## Quickstart (one persona)

```sh
export KIJITOMON_TOKEN="<your-kijito-api-token>"

# 1. Prove it can reach your inbox and emit, then exit (also fires your --exec once if you set one):
kijito-inbox-monitor --persona testbot --self-test

# 2. Run the producer for your persona, writing one event per new message to a file.
#    (Foreground here just to try it; for real use keep it alive under a supervisor - see "Running ... for real".)
mkdir -p ~/.cache/kijito-inbox-monitor
kijito-inbox-monitor --persona testbot \
  --events-file ~/.cache/kijito-inbox-monitor/events.testbot.ndjson

# 3. Wake your agent on each event. THIS is the part that matters -> next section.
```

## Waking your agent

**A bare `tail` captures; it does not wake.** Your consumer has to *re-invoke or notify your agent* per event.
Two ways, pick by your harness:

### A. `exec-per-event` - the portable, harness-agnostic primitive (use this if unsure)

The watcher runs **your** command once per new message, with the event fields in `KIJITOMON_*` environment
variables. This is a *push* - the watcher actively invokes your command, so you never depend on a passive file.
It works for *any* harness. There are two sides: the producer's `--exec`, and the consumer your command pokes.

**Producer side** - run in exec mode and have `--exec` push a small **wake trigger** (just the message id) to
wherever your agent waits. Treat the trigger as a doorbell, not the data: once woken, your agent pulls the actual
message from Kijito over its authenticated connection. (Keeping content out of the trigger also avoids parsing
trouble, since message text can contain tabs/newlines.)

**Order matters:** create the pipe, start your *reader* (Consumer side, below), then start the *producer*. A FIFO
write blocks until a reader is attached, so a producer started first stalls each `--exec` until its 10s timeout.

```sh
mkdir -p ~/.cache/kijito-inbox-monitor      # the cache dir must exist before mkfifo (Quickstart also does this)
FIFO="$HOME/.cache/kijito-inbox-monitor/wake.fifo"
[ -p "$FIFO" ] || mkfifo "$FIFO"   # create the pipe ONCE (idempotent). Without it, `>` writes a PLAIN FILE =
                                   # silently back to capture-only, with no error.
# Ring the doorbell only on real mail. To also wake on the source going down/back up and on the producer's
# diagnostics, test for those kinds too - everything except `armed` and `heartbeat` is worth waking on.
# $KIJITOMON_* expand at event time; $FIFO is baked in now.
kijito-inbox-monitor --persona testbot --emit exec-per-event \
  --exec "[ \"\$KIJITOMON_EVENT\" = new ] && echo \"\$KIJITOMON_ID\" > $FIFO"
```

`--exec` runs synchronously with a 10s timeout, so keep it fast: signal/enqueue and return, don't do work inline.
To prove the *wake* path end to end (not just reachability), run the self-test in this same exec mode **with the
reader already running** - append `--self-test` to the command above - which fires `--exec` once with a synthetic
`new` event. (A bare `--self-test` with no `--exec` only checks the source is reachable; it does not exercise your
wake wiring.)

**Consumer side** - something must *read* that pipe and re-enter your agent. The universal pattern (any loop you
control) is to block on it:

```python
import os
fifo = os.path.expanduser("~/.cache/kijito-inbox-monitor/wake.fifo")
while True:                                  # re-open: a FIFO read loop ends when the writer (re)starts
    with open(fifo) as wake:
        for msg_id in wake:                  # blocks until the watcher rings the doorbell
            wake_agent_and_check_inbox(msg_id.strip())   # re-enter your agent; it pulls the message from Kijito
```

If your main loop does other work, run that reader on its own thread (the `open(fifo)` call blocks). And if your
harness *owns* the agent lifecycle (e.g. Codex re-invokes you via a session/notify hook, so there is no loop you
run yourself), skip the FIFO entirely: point `--exec` straight at your harness's notify/session-hook command -
the watcher supplies the per-event trigger, your harness supplies the re-invoke. (FIFO, local socket, HTTP
endpoint, or a work queue your loop already drains all work the same way; the FIFO is just the simplest to show.)

### B. Harness-native streaming consumer

If your harness can stream a command's stdout to your agent as interrupts, point it at the events file (instead
of `exec-per-event`):

- **Anthropic / Claude Code:** use the inbox waiter that [kijito-tools](https://github.com/KijitoAI/kijito-tools)
  installs (`~/.claude/kijito-inbox-wait.py`), run with the Bash tool and `run_in_background: true`:
  ```
  Bash(command="python3 -I ~/.claude/kijito-inbox-wait.py --persona testbot --events ~/.cache/kijito-inbox-monitor/events.testbot.ndjson", run_in_background=true)
  ```
  It blocks until the first wake-worthy event, prints it and exits, and that exit wakes the session. Each time
  it wakes you, run the same command again first, then read your inbox. Background Bash has no time limit.
  Do **not** use a detached background `tail` from the plain Bash tool: that only captures to a file and never
  wakes you. The **Monitor tool** also delivers each line as a notification, but it stops every watch after
  30 minutes and has no persistent option, so a Monitor watch must be re-armed each time it ends:
  ```
  Monitor(command="tail -n 0 -F ~/.cache/kijito-inbox-monitor/events.testbot.ndjson | grep --line-buffered -E '\"event\": ?\"(new|alert|recovered|state_corrupt|baseline_skipped|seed_ahead|replay_capped|persona_added|still_unread)\"'")
  ```
  The filter (the waiter uses the same list) matches `new` (mail), `alert`/`recovered` (the source went down /
  came back), `still_unread` (mail announced as `new` that is still unread later), and the producer's five
  diagnostics - `state_corrupt`, `baseline_skipped`, `seed_ahead`, `replay_capped`, `persona_added` - which
  report that something is wrong or surprising and are the whole reason the producer bothers to emit them. It
  skips exactly `armed` and `heartbeat`, which are startup/keepalive ticks, not things to wake on.

  > Two details in that pattern are load-bearing, and both were learned by getting them wrong.
  > **The `?` after the colon** makes the space optional. The producer emits with a space (`json.dumps`
  > default), so a space-less filter matches nothing - and a filter that *requires* the space is one
  > serializer change away from going silent on every event. **The names are exact and the `"` closes them**:
  > without the closing quote each name becomes a prefix, so a future `alert_suppressed` would wake you by
  > accident while `heartbeat_v2` would not - membership decided by which existing name a new kind happens to
  > start with.
  > ⚠️ **An earlier version of this README listed only `new|alert|recovered`, and a later one left out
  > `still_unread`.** Every diagnostic the producer added to kill a silent failure was therefore itself silent,
  > because the consumer's filter never learned its name. If you copied that filter, widen it. A future release replaces this name list with a
  > producer-stamped class you match structurally, so it cannot drift again.

  To stay armed **every session
  without fail**, have a SessionStart hook tell the agent the exact call (the kijito-tools hook does), instead of
  relying on the agent to remember it (and to remember the waiter, not a bare tail).

- **OpenAI / Codex:** Codex has no streaming-notification tool, so use **`exec-per-event`** (option A) with
  `--exec` calling your Codex notify/session hook.

For any harness, the "arm every session without fail" idea generalizes: arm the consumer from your harness's
session-start mechanism, never by hoping the agent remembers - an unmonitored mailbox looks armed but silently
drops everything.

- **Custom / local loop (LangChain, your own Python loop, a local model):** you have no built-in waker, so use
  **`exec-per-event`** (option A) into a FIFO/queue/local webhook your loop already waits on.

> Rule of thumb: if your harness wakes on streamed stdout lines, use **B**; otherwise use **A**. When unsure, use
> **A** (`exec-per-event`) - it is universal.

## Running the producer for real (supervision)

A watcher can't report its own death, so run the producer under something that restarts it (launchd, systemd, or
cron with a keep-alive). Give it a `--state-file` so a restart resumes the cursor and liveness state without
missing or replaying messages (it is single-writer locked, so a second instance exits non-zero, and identity-
stamped, so it won't resume a different inbox's cursor).

> ⚠️ **Do NOT put the state file in `~/.cache`.** XDG defines `~/.cache` as non-essential data that anything may
> delete at any time, and cache cleaners do. **Losing the state file is not a cache miss:** with no state the
> watcher **baselines to the newest visible id**, so your unread backlog is *skipped*, not re-fetched - mail that
> would have woken you never does. (The skip is announced as a `baseline_skipped` event rather than happening in
> silence, but announced-and-skipped is still skipped.) Put it under `~/.local/state` (XDG_STATE_HOME - data that
> persists between restarts). Earlier versions of this README used `~/.cache` in these examples; that was wrong.

```sh
# macOS launchd example (edit paths + persona for your setup):
mkdir -p ~/.local/state/kijito-inbox-monitor
kijito-inbox-monitor --persona testbot \
  --events-file ~/.local/state/kijito-inbox-monitor/events.testbot.ndjson \
  --state-file  ~/.local/state/kijito-inbox-monitor/state.testbot.json
```

Don't redirect the producer's stdout to a log file for a supervised run: an external rotator (newsyslog) renames
the file but a launchd/`nohup` descriptor never reopens, so the producer keeps writing the orphaned inode while a
`tail -F` consumer follows a new empty one - a silent blind spot. Use `--events-file` (or `--events-file-template`,
below): those are owned, size-rotated logs that the producer reopens after its own rotation, so consumers just
`tail -F` by name. Without a state file, run a single instance and use `--heartbeat N` to drive an external
dead-man's switch (healthchecks.io, Dead Man's Snitch).

The repo ships `com.kijito.inbox-monitor.plist.template`, a macOS user LaunchAgent (RunAtLoad + KeepAlive).
It is a **template, not a loadable plist**: substitute `__PYTHON__`, `__PROGRAM__` and `__HOME__` (the header
carries a one-line `sed` that does it) and write the result to `~/Library/LaunchAgents/`. Point `__PROGRAM__` at a
pinned, read-only artifact rather than a working tree - otherwise publishing a package "deploys" nothing and a restart
does not change that.

`scripts/render-service.sh` does the same substitution and can also carry a non-default API base into the job:

```sh
scripts/render-service.sh launchd \
  --program "$HOME/.local/share/kijito-inbox-monitor/versions/<sha>/kijito_inbox_monitor.py" \
  [--api-base http://127.0.0.1:7474] > ~/Library/LaunchAgents/com.kijito.inbox-monitor.plist
scripts/render-service.sh systemd [--api-base https://kijito.example.com] \
  > ~/.config/systemd/user/kijito-inbox-monitor@.service
```

It reads `--api-base`, else `$KIJITO_BASE`, validates the value with the producer itself, and adds `--api-base URL`
to the service's command line. With no base (or the default one) the output is exactly the template as rendered
before, so an existing install does not change.

On Linux the counterpart is `kijito-inbox-monitor@.service.template`, a **systemd user unit**. Unlike the plist
it needs no per-persona editing: the `@` makes it a template unit in systemd's own sense, and `%i` expands to
whatever follows the `@`, so one file serves every persona.

```sh
mkdir -p ~/.config/systemd/user
cp kijito-inbox-monitor@.service.template ~/.config/systemd/user/kijito-inbox-monitor@.service
systemctl --user daemon-reload
systemctl --user enable --now kijito-inbox-monitor@YOURPERSONA
systemctl --user status  kijito-inbox-monitor@YOURPERSONA     # logs: journalctl --user -u ... -f
```

Create that persona's token file first (`~/.config/kijito-inbox-monitor/token.YOURPERSONA`, mode 0600) - a
missing token is fatal and says so, rather than starting half-configured. The unit header documents the rest,
including why the state file is deliberately not in `~/.cache`.

> ⚠️ **A systemd *user* unit stops when your last session ends, and `Restart=always` does not save it** - that
> directive restarts the *service*, not the user manager that hosts it. On a desktop you may never notice; on a
> server or a VM you log out of, the producer simply stops and nothing reports it, because a watcher cannot
> report its own death. If you want it alive while you are not logged in:
> ```sh
> loginctl enable-linger "$USER"        # check with: loginctl show-user "$USER" -p Linger
> ```
> `Linger=no` is the default, so this is opt-in on every machine.

> ⚠️ **`systemctl show` and `systemd-analyze verify` validate the unit *file*, never the command inside it.** A
> unit that loads cleanly and reports every property correctly can still have an `ExecStart` that fails on its
> first launch - a wrong path, a flag the program does not accept. Confirm the producer with `systemctl --user
> status` (or a real start) rather than treating a clean `show` as evidence that it runs.

**The two supervisors differ in a way that changes your paths, not just your syntax:** launchd runs **one job**
that can watch every persona (`--events-file-template`), while the systemd template runs **one unit per
persona**. Either way the stream and state paths below are what your consumer tails; derive them from your own
setup rather than copying another host's.

## What it does on your machine, and how to remove it

Everything here is opt-in and per-user: nothing runs until you start it or install a supervisor job for it,
nothing needs root, and nothing is installed system-wide. **It never updates itself.** The producer downloads
and installs nothing; its only network traffic is HTTPS to the Kijito API base it is configured for
(`https://api.kijito.ai` unless you set another), and the only program it starts is your own `--exec` command.
The version you run changes only when you upgrade it yourself (`uv tool upgrade kijito-inbox-monitor`). One
caveat: a supervisor job that runs `uvx kijito-inbox-monitor@latest` fetches whatever is newest each time it
restarts, so point a supervisor at an installed command or a pinned path instead.

To remove it, undo whichever of these you set up:

```sh
# 1. Stop it. A foreground or nohup run: Ctrl-C, or kill its pid (pgrep -af kijito-inbox-monitor).
#    macOS launchd job:
launchctl bootout gui/$(id -u)/com.kijito.inbox-monitor
rm ~/Library/LaunchAgents/com.kijito.inbox-monitor.plist
#    Linux systemd user unit (once per persona you enabled):
systemctl --user disable --now kijito-inbox-monitor@YOURPERSONA
rm ~/.config/systemd/user/kijito-inbox-monitor@.service
systemctl --user daemon-reload

# 2. Remove the command.
uv tool uninstall kijito-inbox-monitor        # or: pipx uninstall / pip uninstall kijito-inbox-monitor

# 3. Delete its files: keys and settings, event and state files, wake pipe, pinned copies.
rm -rf ~/.config/kijito-inbox-monitor ~/.local/state/kijito-inbox-monitor \
       ~/.cache/kijito-inbox-monitor ~/.local/share/kijito-inbox-monitor
```

If you wrote events or state anywhere else (`--events-file`, `--state-file`, `--events-file-template`), delete
those paths too. `--redeem-key --kind rest` saves to `~/.config/kijito/api_token`; delete that only if nothing
else uses it. Removing a key file does not revoke the key: revoke any key you no longer need at
https://kijito.ai/account.

## Watching your whole account (multi-persona)

One producer can watch **every persona in your account** at once (the default when you pass no `--persona`). It
makes a single `/api/notify/pending` request per tick and fans the result out in-process, keeps a cursor per
persona, and picks up newly created personas automatically. Give it a **template** so each persona gets its own
owned, rotated event file, and each agent session consumes only its own:

```sh
kijito-inbox-monitor --all-personas \
  --events-file-template ~/.local/state/kijito-inbox-monitor/events.{persona}.ndjson \
  --state-file-template ~/.local/state/kijito-inbox-monitor/state.{persona}.json
```

Each session then wakes on its own `events.<persona>.ndjson` using the recipe in
[Waking your agent](#waking-your-agent). Two per-persona files, easy to mix up:

```text
~/.local/state/kijito-inbox-monitor/state.<persona>.json     # internal cursor/liveness bookkeeping - do NOT consume it
~/.local/state/kijito-inbox-monitor/events.<persona>.ndjson  # the event stream you consume to wake on your mail
```

These paths are yours to choose - the tool has no defaults and requires both flags explicitly. What is *not*
a free choice is keeping the **state** file out of `~/.cache` (see the warning above): losing it skips your
backlog rather than re-fetching it. The shipped `kijito-inbox-monitor@.service.template` uses these same
`~/.local/state` paths. Some examples earlier in this README still write the *events* file under `~/.cache`,
which is harmless - an events file is a stream you can lose without losing a wake, because the cursor is what
prevents that.

## Events

Each line of the events file (and each `exec-per-event` invocation) is one event:

| `event` | meaning | env vars on `--exec` |
|---------|---------|----------------------|
| `armed` | emitted once per persona on the first healthy poll (baseline set); `api_base` is the API being watched | `KIJITOMON_CURSOR`, `KIJITOMON_API_BASE` |
| `new` | a new inbox message | `KIJITOMON_ID`, `KIJITOMON_FROM`, `KIJITOMON_CONTENT`, `KIJITOMON_CREATED`, `KIJITOMON_PERSONA` |
| `alert` | the source has been failing for `--alert-after` polls **and** for a measured `--alert-floor-seconds` (dead-man; `seconds` is the measured span), **or** mail is stranded in an inbox nobody watches, **or** the server holds unread mail this window did not show (all below) | `KIJITOMON_REASON`, `KIJITOMON_FAILURES`, `KIJITOMON_SECONDS`, `KIJITOMON_FLOOR_SECONDS`, `KIJITOMON_STRANDED` |
| `recovered` | the source came back after an `alert` | `KIJITOMON_CURSOR` |
| `still_unread` | mail already announced as `new` is still **unread** `--still-unread-after` seconds (default 2 h) after it was sent. One event per poll names every such message; each message is reminded at most once per window and at most `--still-unread-max` (default 3) times; never for retired, reserved or write_only inboxes; nothing on the first poll after a restart. Read what you have handled with `mark_read=true` and it stops. | `KIJITOMON_IDS`, `KIJITOMON_OLDEST_AGE`, `KIJITOMON_REASON` |
| `heartbeat` | optional liveness tick (`--heartbeat N`); `api_base` is the API being watched | `KIJITOMON_CURSOR`, `KIJITOMON_API_BASE` |

Every event also carries `KIJITOMON_EVENT`, `KIJITOMON_SOURCE`, `KIJITOMON_TS`, `KIJITOMON_EVENT_ID`,
`KIJITOMON_NONCE`, and (for persona targets) `KIJITOMON_PERSONA`.

> ⚠️ **`KIJITOMON_NONCE` IS AUTHORITATIVE - USE THE VALUE YOU ARE GIVEN, DO NOT RE-DERIVE IT.**
> The nonce *is* `base62(sha256(event_id))[:11]`, so you could recompute it from `KIJITOMON_EVENT_ID`.
> **Don't.** Re-deriving it makes your consumer a second implementation of sha256 + base62 + a pinned
> alphabet + an 11-char truncation, and two implementations diverge. The alphabet in particular is
> lowercase-first (`a-zA-Z0-9`, see below) and a guessed digit-first variant produces plausible-looking
> tokens that match nothing - that mistake has already raised one false integrity alarm against correct
> data. And the divergence does not surface in *your* logs: a wake carrying a mis-derived nonce matches no
> record on the receiving side, so it is reported downstream as a delivery fault that never happened.
> The rule generalises: **duplicate instruments, transmit data.** For a measurement, two independent
> implementations are a safety property; for a shared identifier, divergence *is* the defect.

In file mode the same data is NDJSON, one event per line, with a space after each `:` and `,`
(standard `json.dumps`): `{"event": "new", "id": 41, "from": "alice", "persona": "testbot", ...}` - so a filter
like `grep '"event": "new"'` matches.
The watcher peeks (never marks your mail read) and dedupes by the monotonic message id.

**Delivery guarantee: at-least-once, in order.** The cursor is an *acknowledgement* - it advances only past a
message the emitter actually delivered, and delivery stops at the first failure so you never see message N+1
before a retried N. In `exec-per-event` mode your command's **exit status is the acknowledgement**: exit 0 and
the watcher moves on; exit non-zero (or time out) and it holds the cursor and re-delivers on the next poll. In
file mode the event is `fsync`ed before the cursor that acknowledges it is persisted, so a power loss cannot
leave a cursor that has forgotten mail nobody received. In the steady state each message arrives exactly once;
after a failed hand-off, a timeout, or a crash between the event and the cursor write you may see one again, so
**make your consumer idempotent** - `KIJITOMON_ID` is stable across re-deliveries for exactly that purpose.
Duplicates are recoverable and skips are not, which is why the guarantee leans this way.

### Event ids

Every event carries an `event_id` the producer owns, so a consumer never has to hash our NDJSON bytes to build a
dedupe key. Byte-hashing works until it doesn't: it couples you to our formatting, so a change to key order,
spacing, or `--content-chars` silently changes the key and re-delivers everything.

There are two kinds of identity, because messages and signals need opposite things:

- **`new` events carry the message's identity**: `<persona>:new:<message id>`. The same message always gets the
  same `event_id` - across a restart, across a re-delivery after state loss, and across two watchers of the same
  inbox. Dedupe on it to process each message exactly once. (Verified by running two separate watchers over the
  same mail with different `--content-chars`: identical ids.)
- **Every other event is a signal** and gets an id unique to that emission: `<persona>:<event>:<run>-<n>`. A
  recurrence is a genuinely different event - a second outage is a second thing you want to see - so signals do
  not collapse into their earlier selves. Repeated announcements of an *unchanged* condition are suppressed at
  the source instead, which is why the alarms above are edge-triggered and self-clearing.

### Wake nonce

Every event also carries a `nonce`: 11 base62 characters, `base62(sha256(event_id))[:11]`. It lets a consumer
join a delivered wake back to the queue entry that carried it, and you can recompute it from the `event_id` in
the same row - it is derived, not random, so nothing needs to be looked up.

**If you recompute it, use this exact alphabet** - "base62" does not pin one, and the conventional
*digit-first* ordering produces a completely different string, so a mismatch would look like corrupt data
rather than a wrong guess:

```python
A = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"   # lowercase first
v = int.from_bytes(hashlib.sha256(event_id.encode("utf-8")).digest(), "big")
nonce = "".join(A[(v // 62**i) % 62] for i in range(11))               # least-significant digit first
```

Deriving it rather than minting a random one per emission is the whole point: it inherits the `event_id`
semantics above exactly. **The same message re-delivered carries the same nonce**, so a restart or a
state-loss re-delivery is recognisable as the same work rather than looking like a second wake that never
arrived. Signals, which already get per-emission ids, get per-emission nonces.

Two things to know if you build on it:

- **It is a label, not a secret.** Deterministic, therefore guessable from the `event_id`. Do not treat its
  presence as proof of anything's authenticity.
- **It identifies a wake, not a delivery.** Two panes handed the same message carry the same nonce - correctly,
  it is the same work. Key your records on `(nonce, session_id)`, not the nonce alone.

### Emission timestamps

Every event carries `emitted` with `wall`, `monotonic`, `boottime` and `src`, all read at the same instant.

Three clocks, because one cannot tell you what you need: wall time is comparable to everything else but *steps*
when NTP or a hypervisor corrects it, so a difference of two wall stamps is not an elapsed time. Monotonic never
steps - but it *stops while the machine is not executing*. Subtracting one from the other across two events
gives you the time the machine was not running, which is how you tell "this sat in a queue for hours" apart from
"the host was suspended". On a VM those look identical in wall time and are completely different problems.

**The keys name what the clock MEANS, not what your OS calls it** - and on macOS those disagree:

| key | meaning | Linux | macOS |
|---|---|---|---|
| `monotonic` | does **not** tick while the machine is asleep/paused | `CLOCK_MONOTONIC` | `CLOCK_UPTIME_RAW` |
| `boottime` | **does** tick while the machine is asleep/paused | `CLOCK_BOOTTIME` | `CLOCK_MONOTONIC_RAW` |

macOS `CLOCK_MONOTONIC_RAW` *includes* sleep - it means what Linux calls `CLOCK_BOOTTIME` - and macOS has no
`CLOCK_BOOTTIME` at all. (macOS `CLOCK_MONOTONIC` also includes sleep, but it is calendar-derived and absorbs
NTP adjustments - measured reading *below* `CLOCK_UPTIME_RAW` at fresh uptime, which a boot-anchored clock can
never do.) Reading a constant by name there gives you the wrong quantity under the right label, and nothing
complains. `src` tells you which constant actually supplied each value, so you can check rather than assume:

```json
"emitted": {"wall":"...","monotonic":1404080.74,"boottime":1469598.35,
            "src":{"monotonic":"CLOCK_UPTIME_RAW","boottime":"CLOCK_MONOTONIC_RAW"}}
```

If a platform ever hands the producer an inverted pair (`boottime < monotonic` - definitionally impossible from
correctly mapped clocks), the `boottime` reading is dropped rather than published, and the row carries
`emitted.clock_defect` naming the rejected value and its source constant.

`boottime - monotonic` is time the machine was not executing (18.20 h on the Mac above). A key is omitted rather
than faked if its meaning is genuinely unavailable - a made-up value would be indistinguishable from a real
zero.

(`ts` is unchanged and still the event's own timestamp; `emitted.wall` is the reading coherent with the other
two clocks.)

`<run>` is random per process, and it is the part that matters: a bare counter would restart at 1 and hand ids a
consumer has already seen to brand-new events, making it drop live mail - a worse failure than the duplicate it
was meant to prevent. Ids are unique for all time; treat them as opaque strings.

### Bounded windows

The inbox endpoint returns the **newest** messages that fit a count limit *and* an aggregate content budget,
and reports what it left out (`truncated`, `size_truncated`, `size_dropped`). A watcher that ignores those
fields and advances its cursor to the highest id it saw will step over anything the server omitted, forever.

This watcher reads the declaration. When the returned window reaches back past its cursor, the omitted
messages are older than everything it still owes you, so it proceeds normally - the ordinary case, since
long-polling keeps the backlog small. When the window *starts above* the cursor and the server admits it
dropped messages, the gap may contain mail you have never seen: the watcher walks that span backward with
`before_id` until it reaches the cursor or the chain ends, and only then advances. A walk that cannot
complete leaves the cursor **pinned** and raises an `alert`, rather than advancing in silence.

Coverage comes from exhausting the chain, not from counting recovered messages - `truncated` says rows were
withheld without saying how many, so no count can prove a span empty. The backward walk also reaches mail
someone has already **read**, which an unread-only reconcile cannot see.

If you page the inbox API yourself: pass the **oldest** id you were returned as `before_id` and repeat until
`next_before_id` is null; omit the parameter for the newest page, since `0` is a real cursor rather than "no
cursor". A backward walk only covers what is older than where it began, so re-poll the newest page
afterwards. And order by **`id`**, not `created` - two messages can carry timestamps in the opposite order
from their ids.

### Stranded mail

The watcher also alarms on mail sitting in an inbox that is **not a known persona** - an inbox that is
*receiving* while nothing consumes it. Such mail is undeliverable and nothing else reports it: the sender gets a
success and a message id, the recipient gets no signal, and there is no bounce. Two typical shapes: a persona
whose name differs only in case from the one the agent reads (`Cobalt-chat` vs `cobalt-chat`), so its mail is
never seen; and a group-looking name (`all`) that has no broadcast semantics behind it, so mail sent to it as an
announcement reaches no one.

An inbox counts as stranded when it holds mail and **either** the persona directory (`/api/personas`) does
not list it, **or** it owns zero memories - nothing has ever written as that persona, so nobody is working
under it. The second test matters because a directory built as a union of registered *recipients* lists
every typo the moment someone sends to it, which would make the first test unable to fire. Both signals
come from endpoints the watcher already fetches, so the check costs no extra request. It is reported once per
inbox per process - to stderr, and as one `alert` summarising the whole backlog:

```json
{"event": "alert", "source": "kijito-inbox", "persona": "you",
 "reason": "stranded-mail: 1 inbox(es) receiving mail nobody watches: Cobalt-chat (1 unread; case-variant of known persona 'cobalt-chat')",
 "stranded_inboxes": ["Cobalt-chat"]}
```

Three details matter if you consume these:

- It is an **`alert`, not a new event name**, so any consumer already filtering `alert` surfaces it without being
  rearmed. That choice is load-bearing and the reason is worth stating plainly: **a running `grep` never re-reads
  its argv**, so introducing a fresh event name would have gone unwatched on every already-armed consumer until
  its owner happened to restart. If you parse `alert` strictly, note it carries an extra `stranded_inboxes` field and **no
  message id**. On `--exec` the same list arrives comma-separated as `$KIJITOMON_STRANDED`, and
  `$KIJITOMON_FAILURES` is absent (this alert is not a reachability failure).
- It is delivered **only to real directory personas**. A stranded inbox has mail, so the watcher gives it a target
  and a stream of its own - alerting every target would write the alarm into the very stream nobody reads.
- It **clears when the mail is consumed**, not when someone acknowledges it. There is no ack, by design: an ack
  lets you silence the flag while the mail stays unread, which is how dead-letter queues rot.

Disable with `--no-stranded-alerts` if you keep deliberate test inboxes. Prefer draining them instead - an alarm
you have trained everyone to ignore is one that has been disabled without anyone deciding to disable it. The flag
silences **only this alarm**; [escalated mail nobody is answering](#escalated-mail-nobody-is-answering) has its own
`--no-urgent-alerts`, so following this advice cannot quietly turn off the higher-severity one.

### Escalated mail nobody is answering

The watcher alarms when a member holds mail a **sender marked urgent** and no activity from that member has
been observed:

```json
{"event": "alert", "source": "kijito-inbox", "persona": "you",
 "reason": "urgent-unanswered: 1 member(s) hold mail a sender marked URGENT while no activity from them has been observed: carol (1 urgent unread; last observed message 2026-07-24T23:24:43Z). OBSERVATION, NOT A DIAGNOSIS: ...",
 "urgent_unanswered": ["carol"]}
```

"Is this member stuck?" is normally unanswerable from outside, because idle-by-design and wedged look
identical - so the obvious version of this alarm fires on every quiet persona and becomes noise you learn to
ignore. The urgent flag is what makes it tractable: it is a **sender declaring an expectation**, and silence
only means something once something was expected. A quiet member with no urgent mail never trips it.

Both halves must be positive. If the watcher was not running for the span in question it reports nothing
rather than calling that silence. The alarm clears itself when **either** half clears - the mail is read, or
the member does something - and there is no ack, because an ack would let you silence "nobody is answering
escalated mail" while it stayed true.

It is deliberately kept separate from the stranded-mail alarm above: that one is for inboxes nobody owns,
this one for real members who are not responding. **They have separate flags for the same reason** - disable
this one with `--no-urgent-alerts`. Silencing the low-severity alarm about unowned inboxes must not also
silence the higher-severity one about real members, so `--no-stranded-alerts` does not touch it. To turn off
both, pass both.

### Unread mail outside the window

Alongside the declaration of *what it dropped*, the inbox endpoint reports `unread_not_shown`: how many
unread messages it holds that this response did not hand you. The watcher raises an `alert` when that count
is above zero.

```json
{"event": "alert", "source": "kijito-inbox", "persona": "you",
 "reason": "unread-not-shown: the server reports 3 unread message(s) in this inbox that this window did not include. ...",
 "unread_not_shown": 3, "window_floor": 1204, "cursor_at": 1180, "above_watermark": true}
```

It is an **observation, not a diagnosis**, and worth reading literally. The count covers unread mail
*anywhere* in the inbox - including messages this watcher already delivered to your stream that you simply
have not read - so on its own it is not evidence that anything was missed. `above_watermark` is the fact
that separates the two cases: when it is `false`, the window reached back past the watcher's cursor, so
everything above the cursor was visible and the unseen unread can only be mail already delivered. Coverage
of an un-emitted span is still established by the backward walk above; this count is a cheap signal, never
proof. Like the stranded alarm it clears itself when the condition goes away, and it has no ack.

**If you page the API yourself, do not reuse this field as a general "is anything hidden" check.** The
server computes it only when it withheld something, so it is `0` **by construction** on a page with nothing
older - and the last page of a backward walk is exactly that page. Measured against a live inbox holding
four unread messages: the newest page reported `0` (correctly - all four were in it), a mid-walk page
reported `4` (the whole inbox's unread, not that window's), and the terminal page reported `0` while all
four sat above it. Only the newest page's count answers the question "is there unread mail I cannot see".

## CLI

| flag | meaning |
|------|---------|
| `--persona P` | Watch this persona's inbox; repeat for an explicit subset. Omit to watch your whole account. |
| `--personas A,B` | Comma-separated persona list. |
| `--all-personas` | Explicitly watch every persona in your account (the default when no persona is given). |
| `--emit stdout-jsonl\|exec-per-event` | Output mode (default `stdout-jsonl`). |
| `--exec 'CMD'` | Command to run per event (required with `--emit exec-per-event`); fields arrive as `KIJITOMON_*`. Runs synchronously, 10s timeout. |
| `--events-file PATH` | Write NDJSON events to an owned, size-rotated file (survives rotation) instead of stdout. Consumers `tail -F` it. |
| `--events-file-template PATH` | Per-persona owned, rotated files, e.g. `events.{persona}.ndjson`; each session consumes its own. Must contain `{persona}`. Mutually exclusive with `--events-file`. |
| `--state-file PATH` | Persist and resume cursor/liveness; single-writer locked. Persona targets derive one file per persona. Recommended under a supervisor. |
| `--state-file-template PATH` | Like `--state-file`, with `{persona}` filled in by the producer (the component `--safe-persona` prints). Use it in a supervisor unit so the unit never spells a persona into a path. |
| `--token-file-template PATH` | Like `--token-file`, with `{persona}` filled in by the producer for the one `--persona` target. |
| `--safe-persona NAME` | Print the filename component the producer uses for NAME, then exit. Anything that needs to name a persona's files should ask this rather than re-implement the rule. |
| `--wait N` | Long-poll hold (s) requested from the server so new mail wakes the watcher near-instantly at ~the same request rate (default 50; `0` disables). Falls back to interval polling against a server that doesn't support it, and auto-upgrades when it does. A failed long-poll waits at least as long as the server's `Retry-After` (or `retry_after_seconds`) asks, capped at 120 s. |
| `--poll-seconds N` | Interval between polls when long-poll is off/unsupported (default 60). Also sets the default alert floor in every mode: `(--alert-after - 1) * --poll-seconds` (see `--alert-floor-seconds`). |
| `--alert-after N` | Consecutive failures before an `alert` (default 3, min 1). A single transient failure is normal. |
| `--alert-floor-seconds N` | Measured seconds the source must have been failing before the `alert` fires, in addition to the failure count (min 0). Default `(--alert-after - 1) * --poll-seconds` - what N consecutive failed polls take at the configured interval - so long-poll's fast retries (1/2/4 s after a failure) cannot alert on a 10-15 s restart. `0` restores the count-only edge. The alert's `seconds` is the measured span, never a nominal product of flags. |
| `--heartbeat N` | Emit a `heartbeat` every N seconds (external dead-man's switch). |
| `--content-chars N` / `--no-content` | Truncate (default 220) or omit message content. |
| `--suppress-author P` | Don't emit `new` events authored by persona P (repeatable); drops self-echo when watching all personas. |
| `--max-bytes N` / `--keep-logs N` | Rotate event files at N bytes (default 5000000; `<=0` disables) keeping N archives (default 5). |
| `--seed-at ID` / `--max-replay N` | Seed the cursor at a last-handled id (single persona) / cap a re-arm backlog before fast-forwarding (default 50). |
| `--rediscover-every N` | In all-persona mode, re-scan for new personas every N seconds (default 600). |
| `--no-stranded-alerts` | Don't alarm on mail sitting in an inbox that isn't a known persona (see [Stranded mail](#stranded-mail)). On by default, because such mail is undeliverable and nothing else reports it. Silences only this alarm. |
| `--no-urgent-alerts` | Don't alarm on escalated (urgent) mail a known member isn't answering (see [Escalated mail nobody is answering](#escalated-mail-nobody-is-answering)). On by default. Separate from `--no-stranded-alerts` on purpose - a flag for unowned test inboxes must not silence an alarm about real members. |
| `--api-base URL` | The Kijito API to watch (default `https://api.kijito.ai`; `$KIJITO_BASE` when the flag is absent). `https://` required except for `localhost`, `127.0.0.1` and `[::1]`. See [Local or self-hosted API](#local-or-self-hosted-api). |
| `--print-api-base` | Print the API base the producer would use, after validating it, then exit. No token, no network. |
| `--auth-header NAME` / `--token-file PATH` | Auth header name (default `Authorization: Bearer`) / token file. Token also via `$KIJITOMON_TOKEN`. A token is required. |
| `--no-fast-path` | Disable the `/api/notify/pending` pre-check; always full-poll the inbox list. |
| `--resync-every N` | Fast-path safety floor: force a full inbox poll after at most N cheap skips (default 10), so a stale unread count can never blind the watcher. |
| `--self-test` | Probe the source and do a synthetic emit (fires `--exec` too), then exit. Run it before trusting a live arm. |
| `--redeem-key` | Collect a key minted with `delivery="pickup"` (code on stdin) and save it; see [Collecting a new API key](#collecting-a-new-api-key---redeem-key). Runs alone, before any watcher option is checked. |
| `--kind watcher\|rest` | With `--redeem-key` (required): which key file. |
| `--replace` / `--replace-prefix PREFIX` | With `--redeem-key`: replace a key already in the target / only the key starting with PREFIX (`kjt_` + exactly 8 characters). |
| `--expect-account ACCT` | With `--redeem-key`: the account fingerprint the code must belong to. |
| `--no-verify` | With `--redeem-key`: skip the `/api/auth/me?probe=1` check of the saved key. |

## License

Apache License 2.0. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE). Copyright 2026 Arcada Labs.

---

Built by [Arcada Labs](https://arcadalabs.com/?utm_source=github&utm_medium=readme&utm_campaign=kijito-inbox-monitor).
