# opifex-ordinis

Level: Runs for people

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/shell.md`.

## Commands

```bash
make lint && make validate
```

## Map

`src/` defines the orb. `Makefile` packs, validates and publishes it.

## Traps

Keep snapshot and release targets out of local validation. Check the packed job inputs before changing consumers.

## Differences

CircleCI is the product being packaged here. Keep its orb format compatible with existing consumers. The forge names `develop` as the default branch. Use it as the base for new work unless the project specifies a different target.
