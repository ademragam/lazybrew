# Lazybrew

What’s installed? What’s outdated? Why is this package even here? That’s a few
`brew` commands before you’ve changed a thing.

The idea is to give Homebrew the same keyboard-first workflow as
[lazygit](https://github.com/jesseduffield/lazygit#elevator-pitch).

**Lazybrew** puts formulae and casks beside their details in your macOS
terminal. Pick a package, review the exact install or upgrade command, and
watch it run in the same view.

## Quick start

From the repo checkout, start Lazybrew with `go run .` or install it with
`go install .`.

You’ll need macOS, Go 1.26+, `brew` on your `PATH`, and a terminal at least
44 columns by 14 rows. For an installed build, put Go’s bin directory on your
`PATH` and run `lazybrew`.

Press **Ctrl+F**, type `ripgrep`, and hit **Enter**. Select a result and press
**Enter** again for Homebrew’s full package info. Use **Tab** to switch views
and **?** to see available shortcuts.

Use only trusted Brewfiles in Maintenance. Homebrew executes them as Ruby.

## Develop

Run `go test -race ./...` and `go vet ./...`. See [AGENTS.md](AGENTS.md) for repo
conventions and macOS build commands.
