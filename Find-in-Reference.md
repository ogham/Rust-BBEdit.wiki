Rust-BBEdit supports searching the [standard library docs](https://doc.rust-lang.org/std/) with the <kbd>Search › Find in Reference...</kbd> menu command, which is bound by default to <kbd>⇧⌘-</kbd>.

Simply put the caret on a word (or type it in) and run that command, and your web browser will open with a search for it.


## Dash

Since [BBEdit 10.5.6](http://www.barebones.com/support/bbedit/arch_bbedit1056.html), it'll instead open [Dash](https://kapeli.com/dash) for all docs if you have that installed. You can turn this off for Rust specifically by running:

    defaults write com.barebones.bbedit UseDashForReferenceLookups_Rust -bool NO

This will make it always open your browser, even if you have Dash installed.