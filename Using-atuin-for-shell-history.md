Installation:

```bash
https://docs.atuin.sh/
```

* This will remap the up arrow key and `CTRL+R` to perform the history search.
* Existing history can be imported using `atuin import auto`.
* By default it runs the command when we press enter. If this behaviour is not required then it can be done by updating `enter_accept = false` in the `~/.config/atuin/config.toml`.
* If you don't want to bind atuin with the up arrow key then update the following line `eval "$(atuin init zsh" in ` `~/.zshrc` to `eval "$(atuin init zsh --disable-up-arrow)"`