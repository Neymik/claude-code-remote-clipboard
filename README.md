# Ctrl+V for images in a remote Claude Code session

Paste a screenshot straight into Claude Code running over SSH, instead of saving it,
`scp`-ing it across, and pasting the path.

**[Read the setup guide →](https://neymik.github.io/claude-code-remote-clipboard/)**

## How it works

Claude Code reads a pasted image from the clipboard of the machine it runs on, and on
a headless server there isn't one. But on Linux it shells out to exactly two commands,
checking nothing but their exit codes — no `DISPLAY`, no X connection:

```sh
xclip -selection clipboard -t TARGETS   -o | grep -E "image/(png|jpeg|jpg|gif|webp|bmp)"
xclip -selection clipboard -t image/png -o > /tmp/<tempfile>
```

So you don't need a real clipboard on the server. You need a program *named* `xclip`,
earlier in `PATH`, that answers those two calls with the image from your laptop —
fetched over a reverse tunnel you already have open for the SSH session.

```
your machine                              the server
────────────                              ──────────
screenshot → clipboard
      ↓
clip-image-server  ──── reverse tunnel ───→  tunnel port (one per session)
127.0.0.1:8377                                     ↓
                                             xclip shim
                                                   ↓
                                             Claude Code
```

Nothing leaves your machine until you actually press Ctrl+V on the server.

If the server is a Mac there is no command to fake, so a small pty wrapper takes the
shim's place — see [A Mac as the server](#a-mac-as-the-server).

## Files

| File | Where it goes |
|------|---------------|
| [`clip-image-server`](clip-image-server) | your machine, `~/.local/bin/` |
| [`clip_et.zsh`](clip_et.zsh) | your machine, sourced from `~/.zshrc` — `clip_et` connects, `clip_reap` cleans up |
| [`xclip`](xclip) | a Linux server, `/usr/local/bin/`, mode 700 |
| [`clip-paste-pty`](clip-paste-pty) | a macOS server, any directory, with `claude` wrapped in it |
| [`index.html`](index.html) | the guide published above |

The scripts share a token — the guide covers it. `xclip` carries it pasted in;
`clip-paste-pty` reads it from `~/.config/clip-image/token`.

## A Mac as the server

On macOS, Claude Code reads the pasteboard in-process. It runs no command you could
replace, and an account you reach over SSH or ET has no pasteboard to fill anyway: the
pasteboard belongs to a GUI login. So `clip-paste-pty` sits between the terminal and
`claude` instead. It relays every byte unchanged. When Ctrl+V goes by while Claude Code
has bracketed paste on, it fetches the PNG through the session's tunnel, saves it under
`$TMPDIR/clip-paste/`, and sends Claude Code the file path as a bracketed paste. Claude
Code turns a pasted image path into an attachment, so you get `[Image #1]` exactly as
with a local paste. No tunnel, no image or any error, and the keystroke goes through
untouched, so the worst case is Claude Code's own "no image" message.

On the Mac:

```sh
install -m 755 clip-paste-pty ~/opt/bin/clip-paste-pty     # any directory works
mkdir -p ~/.config/clip-image
printf '%s\n' '<the token>' > ~/.config/clip-image/token && chmod 600 ~/.config/clip-image/token
```

```zsh
# ~/.zshrc: every interactive `claude` goes through the wrapper. It execs claude
# untouched when not on a terminal, when nested, or with CLIP_PASTE_OFF=1.
claude() { "$HOME/opt/bin/clip-paste-pty" claude "$@" }
```

A function only covers what you type. Scripts that start `claude` themselves (a resume
helper, say) need `exec ~/opt/bin/clip-paste-pty claude ...` in place of
`exec claude ...`. It uses `/usr/bin/python3`, which comes with the Xcode command-line
tools. Requests and failures are logged to `~/Library/Logs/clip-paste-pty.log`; "no
tunnel" there means the client never opened one.

Routing between machines works like the shim's: a port belongs to a session when the
process holding it serves that session's client address. A Mac reached through reverse
tunnels sees every connection from `127.0.0.1`, so there ownership can't tell clients
apart and any live tunnel wins. That's fine for one person's machines and wrong for a
shared box.

## One port per session — claimed by binding, never by asking

A reverse-tunnel port is bound by the `etserver` *daemon*, not by your session. Ask it to
bind a port another client already holds and it does not fail that one request — it
`abort()`s (`TcpSocketHandler.cpp:156`, *"Tried to listen twice on the same port"*) and
every session on the host dies with `Session terminated`.

Checking first does not fix it. Asking which port is free and using the answer a moment
later is a race as wide as the whole handshake, and clients racing each other are all told
the same port is free. So don't ask — **try**: request the forward with
`ssh -O forward -R`, which turns a collision into a harmless non-zero exit, and attach with
a bare `et` (no `-r`) so `etserver` never binds on your behalf.

The probes go over a **single multiplexed connection**, not one login each. `sshd` still
performs the `listen()` and still reports the failure, so the bind is still the test — but
a taken port costs a round trip instead of a full handshake. That matters more than it
sounds: every port below the first free one is held by a live session, so this walk runs on
every connect, and paying a login per port put more than twenty seconds in front of the
terminal on a high-latency link.

And it runs **in the background**. The clipboard is a convenience, so it must never gate the
terminal: `clip_et` hands off to `et` immediately and the tunnel attaches while `et` is still
connecting. Opening a session costs `et`'s own connect and nothing else, no matter how slow
or contended the tunnel setup turns out to be.

## Watch out for terminals that rewrite `ssh`

Warp reuses its own SSH connection (`warpify.ssh.reuse_existing_control_master`) by rewriting
your invocation and **prepending** `-o ControlMaster=yes -o ControlPath=~/.ssh/<hash> -t`.
ssh keeps the *first* value of an option, so Warp's control path wins and yours is never
created. Two things follow, and both bite:

- Your probes address a control socket you do not own.
- `ssh -O exit` on that path closes **Warp's** master — and every session riding on it.

So call the binary by absolute path (`/usr/bin/ssh`), which no alias, function or `PATH` shim
can intercept, and treat `[[ -S $ctl ]]` as the precondition for touching the socket at all.
If it is not there, connect without the bridge rather than close a connection that is not
yours.

The shim then routes each session to *its own* machine's clipboard, identifying the owner
by the peer address of the process holding the tunnel — a fact from the kernel, not
anything a session can set. Where ownership cannot be proved and more than one clipboard
is reachable, it refuses to paste rather than hand over another machine's clipboard.

## Eternal Terminal on a busy server

Lessons from one host carrying many concurrent ET sessions from several machines.

- **`et -x` kills every session you have there, not just stale ones.** It prefixes the
  login with `pkill etterminal -u <user>`, so it takes your live sessions in other tabs
  along with the leftovers. Use it only when you know this is your only session.
- **ET roams; a plain tunnel does not.** ET survives a closed lid and a changed IP
  address. The `ssh -R` beside it is a plain TCP connection, so a network change kills
  it. The session looks fine but paste stops working: `xclip -t TARGETS -o` prints
  nothing. `clip_et` therefore checks its ssh master every 15 s and rebuilds it, and
  re-claims a port, when it is gone. With `ServerAliveInterval=15` and
  `ServerAliveCountMax=3`, paste comes back about a minute after you wake the laptop or
  change networks.
- **A plain `et host` has no tunnel at all.** Only `clip_et` opens one, and it is easy to
  type `et` out of habit. List the host in `CLIP_ET_HOSTS` and the `et` function in
  `clip_et.zsh` routes it through `clip_et` (the host must be the last argument). Shells
  that were already open when you edited `~/.zshrc` still run the old `et`: open a new
  tab or `source ~/.zshrc` first.
- **Don't start several clients in the same second without `--logdir`.** `et` 6.2.x
  names its client log after the current second and creates it exclusively. So when a
  script opens several sessions at once, all but one abort with
  `FATAL ... createLogFile` (the errno it prints is wrong). Give each one its own
  directory: `clip_et host --logdir /tmp/et-$RANDOM` (`clip_et` passes extra arguments
  through to `et`).
- **Through a jumphost, spell everything out.** ET reads `ProxyJump` from `~/.ssh/config`,
  then opens TCP to the alias *name* and logs in with the *destination's* user. Pass the
  jump explicitly, and remember `-p` is the destination's etserver port as the jumphost
  sees it:
  `clip_et dest --jumphost user@jump.example.com -p 2023 --terminal-path 'PATH=/opt/homebrew/bin:$PATH etterminal'`.
  `--terminal-path` applies to *both* hops, so a `PATH=` prefix works on a Linux
  jumphost and a Homebrew destination alike, and an absolute path would break one of them.
- **A jumphost's etserver holds your sessions.** In jumphost mode the session keys live in
  the jump box's etserver memory, so rebooting the jump box ends every session through it.
  To make it a plain pipe instead, give ET's TCP its own `ssh -L` from your machine to the
  destination's etserver, and reach the destination's sshd with `ProxyCommand ssh -W %h:%p
  jump` in `~/.ssh/config`. ET treats `ProxyJump` as jumphost mode; `ProxyCommand` it
  leaves to ssh.
- **The crash reason is not in the journal.** systemd only records `status=6/ABRT`. The
  `abort()` message is in `etserver-<start time>_<pid>.log` under etserver's
  `logdirectory` (default `/tmp`). That name carries the process's *start* time, so a
  crash is in the log of the process started *before* it:
  `grep -l 'listen twice' /tmp/etserver-*.log`.
- **Testing `et` needs a real pty.** Without a console fd it aborts at
  `TerminalClient.cpp:244`, so a tty-less harness fails for reasons unrelated to whatever
  you are testing. Drive it with `expect`. When you script Claude Code itself, match
  single words: its UI draws the spaces between words as cursor movements, so a pattern
  like `Enter to confirm` never matches.

## Keeping it healthy

- **Closing the window no longer leaks a port.** The `ssh -fN` master belongs to init, so
  only `clip_et` can close it. It closes it when `et` returns, and its tunnel loop closes it
  within about 15 s of the shell that ran `clip_et` going away (a closed window or a quit
  terminal app). A master can still be orphaned when the loop dies along with everything
  else, for example after a `kill -9` of the whole process group. That master holds its
  remote port for as long as the server stays up.
- **`clip_reap` finds those orphans; `clip_reap -f` closes them.** It only reports unless
  you pass `-f`. Its only signal is the shell PID embedded in the control path. A live PID
  means leave it alone, so it can miss an orphan but never close a live tunnel. It is
  manual on purpose: an automatic version that also reaped on "control socket missing"
  raced tunnels that had not finished connecting.
- **Keep the client's port ceiling equal to the shim's.** The shim scans only
  `PORT_MIN..PORT_MAX` (8377–8420). A `CLIP_PORT_MAX` above that claims ports the shim
  will never look at, and paste stops with no error.
- **Read the server's port table before calling anything a leak.**
  `ss -ltnp '( sport >= :8377 and sport <= :8420 )'`: ports held by `sshd` are
  current-style tunnels, one per live session. Ports held by `etserver` are legacy
  `et -r` tunnels, which clear only when those sessions end. If they squat the bottom
  of the range, set `CLIP_PORT_MIN` above them.
- **`CLIP_ET_DEBUG=1 clip_et host`** prints per-stage timings (bridge, master, port
  claimed, handoff). Measure before you guess.

## Warp's rc hook can hijack an ET session

Warp's "Warpify" setup puts a line in the server's `~/.bashrc` that prints a
`SourcedRcFileForWarp` escape on every interactive shell. On some Warp builds, seeing it
come back over ET makes Warp type its bootstrap into the pane. Warp then also opens a
hidden ssh connection of its own and waits forever on *"Starting shell…"*. The ET session
is alive the whole time; Warp is waiting on a connection that never answers. If your build
does this, keep the hook quiet under ET and leave it on for plain ssh. Under ET the
shell's parent is `etterminal`; under ssh it is `sshd`:

```bash
[[ "$-" == *i* ]] \
  && [[ "$(ps -o comm= -p $PPID 2>/dev/null)" != *etterminal* ]] \
  && printf '\eP$f{"hook": "SourcedRcFileForWarp", ...}\x9c'   # Warp's original line
```

## Persistence: what helped, what didn't

- `tmux` on the server is fine and the shim handles it (it asks tmux which client is
  attached *now*). But don't auto-start it from a login hook to survive `etserver`
  crashes. tmux does not stop the crash, it only lets you re-attach afterwards. Fix the
  crash instead (no `et -r`) and drop the hook.
- A client-side `dtach` around `clip_et` makes sessions survive quitting the terminal app,
  and the server never sees a reconnect. But Warp's blocks stop working through it. Pick
  one.

## Status

Tested with Claude Code 2.1.220 on both ends — macOS client, Ubuntu 24.04 server, over
both Eternal Terminal and OpenSSH. A PNG round-tripped byte-identical across both, and
three concurrent sessions each pulled the same image. In daily use since with `et` 6.2.x
clients against `etserver` 7.0.0, with several sessions open at once.

The macOS server path was tested with Claude Code 2.1.335 on macOS 26.6, reached over ET
through reverse tunnels on a relay host. Ctrl+V in a real `claude` session produced
`[Image #1]`. The rebuilt tunnel was tested by killing the ssh master: a new one held the
same port 10 s later. The closed-window case was tested by killing the shell: the master
was closed 14 s later.

The client-side clipboard reader has branches for macOS, Linux and Windows. Only the
macOS branch has been run; the other two follow the same shape but are untested.

## Security

While the tunnel is up, anyone with shell access on that server can pull whatever image
is on your clipboard. Fine for a machine you own, bad for a shared one. The token limits
casual access, not someone who can read the shim.

On a macOS server, `clip-paste-pty` sees every keystroke you send to `claude`, as any pty
relay does. It acts only on Ctrl+V and logs only paste attempts, never input. Read it
before you wrap anything in it.

**Between machines**, the shim will not guess. With several people tunnelled to one host,
"use the first port that answers" hands your session someone else's clipboard — a silent
leak of whatever they last copied, which looks only like "my paste didn't update". Each
session is therefore matched to the tunnel whose owning process is connected to *that
session's* client address, read from the kernel rather than from the environment, so a
session cannot claim another machine's tunnel by editing its own variables. Two caveats
worth knowing:

- Ownership is only asserted when the process holding a tunnel serves exactly one client
  address. A legacy `et -r` tunnel is held by `etserver`, which holds every session at
  once, so with two machines connected it is deliberately left unattributed.
- Inside `tmux` a pane keeps the environment of whichever client created the session, so
  the currently attached client is asked instead — otherwise re-attaching from a second
  machine would resolve to the first machine's clipboard.

When ownership cannot be established and more than one clipboard is reachable, the paste
is refused. A missing paste is recoverable; a leaked clipboard is not.
