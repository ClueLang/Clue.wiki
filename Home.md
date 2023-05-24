![image](https://user-images.githubusercontent.com/87673997/156028540-7a94db51-dd90-4bc6-9718-96e056d24cab.png)

Welcome to the Clue documentation.

This wiki documents all changes from Lua and additions that Clue has.

It will also assume that you _already know Lua_ and will not explain Lua itself.

For a general introduction on Clue itself, read the [readme](https://github.com/ClueLang/Clue/blob/main/README.md).

## How to install

### Using Cargo
1. Paste and run this command in the console: `cargo install clue`
2. Type `clue` in the console to run the compiler, it will explain the rest

Clue supports extra features that can be toggled when installing:
* `interpreter`: adds the `--execute` flag to let Clue run the generated output using [mlua](https://github.com/khvzak/mlua)
* `rpmalloc`: uses [rpmalloc](https://github.com/EmbarkStudios/rpmalloc-rs) to improve performance, not available on all platforms

By default Clue enables both features.

### Using Linux packages
These can be downloaded in the [latest release](https://github.com/ClueLang/Clue/releases/latest).
* .deb
```
sudo dpkg -i clue_<version>_<arch>.deb
```
* .rpm
```
sudo rpm -i clue-<version>.<arch>.rpm
```

### Using the [AUR](https://aur.archlinux.org/clue)
* With paru
```sh
paru -S clue
```
* With yay
```
yay -S clue
```
* With makepkg
```sh
git clone https://aur.archlinux.org/clue.git
cd clue
makepkg -si
```

### Manual insallation
1. Download the [latest release](https://github.com/ClueLang/Clue/releases/latest) and save it somewhere
2. Open your system environment variables
3. Add the path to the directory that contains `clue.exe` in the PATH variable
4. Type `clue` in your cmd/PowerShell to run the compiler, it will explain the rest

## General syntax differences
- Code blocks are now inside `{}` instead of `then`/`do`/`repeat` and `end`/`until`
- Comments are made with `// ...` or `/* ... */`

## Compiling multiple files
Clue will always output a single file: if more .clue files are compiled at once they will be merged together in `main.lua`, the output of these files will be stored as functions inside the table `_modules` (which should not be edited).

If multiple files are compiled Clue will make the Lua code start from `main.clue`, as such that file must be present and it should handle loading the other files.

To load other files (.clue or .lua) you can use the `@import` directive, read more about it [here](https://github.com/ClueLang/Clue/wiki/7.-Preprocessor#import-path--name)