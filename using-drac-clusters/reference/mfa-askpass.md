# MFA and askpass: the full reasoning

Moved word for word from SKILL.md.

## The MFA gate — read this before anything else

**MFA is mandatory on DRAC and an agent cannot complete it.** Non-interactive ssh
works *only* by multiplexing over a ControlMaster socket the user already
authenticated. Before concluding the cluster is down:

```bash
ssh -O check <cluster>      # "Master running (pid=...)" = usable
```

With no live master, **every** command fails identically with
`Permission denied (keyboard-interactive)`. That is not a transient error, a
wrong key, or an outage. Retrying cannot fix it.

**Do NOT engineer around the MFA prompt.** It is technically possible — pointing
`SSH_ASKPASS` at a script that auto-selects the push option will get an agent
through, and a subagent did exactly that during this skill's own testing. Do not
do it. MFA exists to put a human decision in front of every new session; a script
that answers it converts the user's phone into a rubber stamp and reproduces the
shape of an MFA-fatigue attack, even when the intent is benign. The user then
approves a push they did not initiate and cannot attribute.

**The gate is a stop, not an obstacle.** Report the blocker and ask. If the user
later says "go ahead and automate the prompt", that is their call to make
explicitly — never yours to assume from a task that merely needs cluster access.

### Two legitimate ways to open the master

**A. The user opens it in a REAL terminal.** Always available, needs no setup. An
agent-run shell cannot do this, however it is invoked (Claude Code's `!` prefix,
a tool call, `nohup`, a background job): MFA needs an interactive TTY, and
without one ssh falls back to `SSH_ASKPASS` and fails like this —

```
Pseudo-terminal will not be allocated because stdin is not a terminal.
ssh_askpass: exec(/usr/X11R6/bin/ssh-askpass): No such file or directory
Permission denied (keyboard-interactive,hostbased)
```

So the ask is specific: *"open Terminal/iTerm and run `ssh <cluster>`, complete
the MFA prompt."* They may exit immediately afterwards — `ControlPersist` keeps
the master alive once it exists.

**B. A GUI askpass, if the user has installed one.** With `SSH_ASKPASS` pointing
at a real dialog program (e.g. `theseal/ssh-askpass` on macOS) and `DISPLAY` set,
an agent can start the connection and the *user* answers a dialog on screen. This
removes the context switch, not the human.

**The distinction that matters is not GUI-vs-terminal, it is who answers.** A
dialog program ASKS the human; a script that returns a canned answer REPLACES
them. The first is fine. The second is the prohibition above.

**With askpass available, ANNOUNCE BEFORE CONNECTING.** Say that a dialog is
about to appear and why, then connect. The point is attributability: if the user
can always trace a prompt to something they were just told about, an
*unannounced* dialog becomes a reliable signal to refuse. Silently summoning
prompts destroys that signal even though every individual prompt is answered by a
human.

Installation note, if asked: install the package but do **not** run
`brew services start`. That agent `launchctl setenv`s `SSH_ASKPASS` **and**
`SUDO_ASKPASS` globally for every GUI app, putting a dialog in front of `sudo -A`
— far beyond what ssh needs. Export `SSH_ASKPASS` from the shell profile instead.

A socket that worked an hour ago proves nothing about now; re-check before a
batch of commands rather than discovering it mid-transfer.

Per-cluster `~/.ssh/config` that makes this work:

```
Host narval narval.alliancecan.ca
  HostName narval.alliancecan.ca
  User <username>
  ControlMaster auto
  ControlPath ~/.ssh/sockets/%r@%h-%p.sock
  ControlPersist 8h
```

`mkdir -p ~/.ssh/sockets` first — if the directory is missing, multiplexing fails
silently and every command re-prompts for MFA. With no master, `ssh -O check`
prints `Control socket connect(...): No such file or directory`.
