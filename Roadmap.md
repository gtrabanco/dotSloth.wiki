# Roadmap
If you want to contribute you can, here I have some ideas. Some are a WIP and I am developing some of them. The cross for a task done, mean that it is merged in master.

## Documentation
- [ ] Documentation for core libraries as API reference.
- [ ] Documentation how to do a script
- [ ] Add java style docbloc and make the documentation with [bashdoc](https://github.com/dustinknopoff/bashdoc).

## UX
- [ ] Make a sloth Theme for Shell PROPMT (Partially done, just for bash by the moment and it is pretty cool).
- [ ] Make installer and restorer to be in the same file

## Testing
- [ ] Integrate [bats](https://github.com/bats-core/bats-core) test
- [ ] Make tests for libraries and scripts

## Core
- [X] Sloth custom aliases for `dotly` and `dot` commands
- [X] Sloth custom command that keeps compatibility with dotly commands (`dot` and `dotly`). Finally done in `dot` command.
- [X] **Automatic Updates (it is done and I will merge it soon through PR).**
- [X] **Separate .bashrc and .zshrc and dotly loading (it is done and I will merge it soon). This makes easier to update any core features.**
- [ ] Typescript shell scripts core (almost done in Dotly but I prefer other way to include the scripts keeping same way of define arguments as in current shell scripts).
- [ ] PowerShell Scripts compatibility
- [ ] Intregrate [Fig](https://fig.io/docs/getting-started) as autocompletion helper.
- [ ] Migrate from [denisidoro docpars](https://github.com/denisidoro/docpars) to [docopts shell](https://github.com/docopt/docopts) (Check if this migration is interesting or not)

## Scripts
- [X] **Script creation from template (this is done and I will merge it soon).**
- [ ] Posix compatibility for all scripts and libraries (maybe not necessary but needs at least, a review).
- [ ] Improve error handling in all scripts and libraries (maybe not necessary but needs at least, a review).
- [ ] **Move files to inside your dotfiles from shell and add it to `symlinks/conf.yaml` file automatically (almost done).**
- [ ] **Managing secrets (almost done). Needs a refactor and some fixes.**

## Installation and restoration
- [ ] *Install on WSL from a Powershell Script (I am Working on this but is not the most important thing right now, right now).*
- [ ] Restore dotfiles in WSL from PowerShell
- [X] **Create your dotfiles in iCloud and restore from it (this is done and I will merge it soon).**
- [X] **Improve receipes to add receipes for custom dotfiles (not in core) and installation check for packages with no the same name as a binary.**

## Package Managers

- [ ] `::update_all` function for `dnf`, `yum` & `pacman` when use `dot package update_all`
- [ ] improve `::update_all` function feedback for `volta` when use `dot package update_all`
- [ ] add `::install`, `::is_installed` & `::package_exists` functions for `composer` & `gem` to be able to use them with `dot package add`
- [ ] `::package_exists` function for `dnf`, `yum` & `pacman` which could make `dot package add` faster when using any of those package managers

It is important to keep compatibility with dotly scripts.

## Marketplace Roadmap
- [ ] Scripts Marketplace (Almost done in feature/marketplace)
- [ ] Migration scripts
- [ ] Dotbot yaml migration files as Sloth Framework do.
- [ ] Themes
- [ ] Binaries (or scripts that are stored in `$HOME/bin` or `$DOTFILES_PATH/bin`). If binary is larger than 5MB should be in the `$HOME/bin`.
- [ ] A way to import/export installed scripts and all stuff as package managers do and have fit dotfiles.