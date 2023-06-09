# Shell completion

The babashka book lists a few completion implementations [here](https://book.babashka.org/#_terminal_tab_completion). This page contains alternatives.

## Bash

```
# babashka tasks completer
_bb_complete() {
    BB_TASKS=$(bb tasks|bb -io '(->> *input* (drop 2) (map #(-> % (str/split #" ") first)))')
    BB_HELP=$(bb help|bb -io '(->> *input* (map #(->> % (re-find #"^  ([-a-zA-Z]+)") second)) (filter some?))')
    COMPREPLY=($(compgen -W "$BB_TASKS $BB_HELP" -- "${COMP_WORDS[$COMP_CWORD]}"))
}
complete -f -F _bb_complete bb # autocomplete filenames as well
```

## Zsh
Save [this `_bb`](https://leahneukirchen.org/dotfiles/.zfunc/_bb) and put it into your `$fpath`.

Or another alternative:
```
# babashka tasks completer
_bb_tasks() {
    local BB_TASKS=(`bb tasks|bb -io '(->> *input* (drop 2) (map #(-> % (str/split #" ") first)))'`)
    compadd -a BB_TASKS

    # complete subcommands and options
    local BB_HELP=(`bb help|bb -io '(->> *input* (map #(->> % (re-find #"^  ([-a-zA-Z]+)") second)) (filter some?))'`)
    compadd -a BB_HELP
    # OR to complete options
    # _gnu_generic #complete options

    _files # autocomplete filenames as well
}
compdef _bb_tasks bb
```
