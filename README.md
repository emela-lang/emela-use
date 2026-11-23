# emela-use

Switch `~/.emela/bin/emela` between [emela](https://github.com/emela-lang/emela) releases and builds of any branch, tag or commit.

```sh
emela-use              # pick with fzf; the right pane shows the commit message
emela-use main         # build origin/main (skipped when that commit is already built) and use it
emela-use fix/foo      # any branch, tag or commit
emela-use release      # the latest release
emela-use 0.28.1       # a given release
emela-use list         # installed versions, * in use
emela-use rm v0.28.1   # remove one
```

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/emela-lang/emela-use/main/emela-use -o ~/.emela/bin/emela-use
chmod +x ~/.emela/bin/emela-use
```

It needs bash, git and curl, cargo to build a ref, and [fzf](https://github.com/junegunn/fzf) to pick interactively.

## How it works

- Each version is in `~/.emela/versions/<name>/emela`, and `~/.emela/bin/emela` is a symbolic link to one of them. The compiler embeds core and std, so the binary runs from any directory.
- A switch replaces the link, not the binary. Overwriting a binary in place keeps its inode, and macOS then kills the new binary on launch.
- An `emela` that `install.sh` installed is moved into `versions/` the first time `emela-use` runs.
- Releases are downloaded with the `install.sh` of emela.
- Refs are built in a clone of their own, `~/.emela/src`, with `cargo build --release`. Its target directory stays, so a build after the first is incremental. The checkout you work in is not touched.
- Running `install.sh` directly afterwards replaces the link with a file; `emela-use` moves it into `versions/` again on its next run.

`EMELA_HOME` (default `~/.emela`) and `EMELA_REPO` (default `emela-lang/emela`) change where it works and what it builds.

## License

Apache-2.0
