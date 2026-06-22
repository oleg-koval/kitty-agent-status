# Contributing to kitty-agent-status

Thanks for taking a look. This is deliberately small - a few POSIX-ish shell
scripts, no dependencies - and the goal is to keep it that way.

## Ground rules

- **No dependencies.** Bash/zsh and the `kitten` remote-control command only.
- **Outside kitty is a no-op.** Every entry point checks `KITTY_WINDOW_ID` and
  exits cleanly when it is unset, so the scripts are safe in any shell.
- **Never break a prompt or a hook.** Color failures are swallowed (`|| true`);
  a missing agent simply means no color. Keep it that way.
- **Don't touch an agent's payload.** The Codex chain forwards arguments
  verbatim; the shell integration only reads the command name.

## Developing

```bash
# core tinter (run inside kitty to see it)
./agent-status.sh working
./agent-status.sh needs-input
./agent-status.sh done

# shell integration, exercised against a stub agent
KAS_BIN=/tmp/log.sh zsh  -c 'source shell/integration.sh; _kas_preexec "codex"; _kas_precmd'
KAS_BIN=/tmp/log.sh bash -c 'source shell/integration.sh; ...'

# installer, against a throwaway HOME (no curl, no real config touched)
HOME="$(mktemp -d)" KAS_SRC="$PWD" bash install.sh
```

## Pull requests

1. Keep the diff focused - one change per PR.
2. `shellcheck *.sh shell/*.sh` clean.
3. Say which shell / agent / kitty version you tested on.

## Reporting bugs

Open an [issue](https://github.com/oleg-koval/kitty-agent-status/issues) with
your kitty version (`kitten --version`), shell, the agent, and what color you
expected vs. saw.
