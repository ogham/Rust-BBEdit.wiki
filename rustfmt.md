Rust-BBEdit gives you a Text Filter that runs `rustfmt` over the current document.


## Usage

To use it, run the <kbd>Text › Apply Text Filter › Rustfmt</kbd> menu command, or choose it from the Text Filters palette. This runs the current selection through `rustfmt`, or the entire file if there’s nothing selected, replacing it with a formatted version.

Unfortunately, it doesn’t yet support formatting with a custom style file (because it’s reading data from standard input, rather than processing a file in place)


## Installation

[rustfmt](https://github.com/rust-lang-nursery/rustfmt) requires you to install it first—see the instructions in its README.

If you don’t have the binary in your `$PATH`, it won’t work. However, it’s not enough to update the path in your bashrc/zshrc/fish_config: BBEdit is an OS X application, and isn’t spawned by a shell! Instead, update your paths globally, such as by editing the `/etc/paths` file.
