# Post-Installation Setup
Steps to follow after completing system setup in [Arch Linux Installation](Arch-Installation).

## Desktop Setup
Note: Make sure Yubikey is plugged in for later GPG configuration.

### Clone dotfiles repository
```
yadm clone --no-checkout --no-bootstrap https://github.com/stilesdev/dotfiles.git
yadm checkout $HOME
```

### Define host settings

If this is a new machine, edit `$HOME/.config/yadm/packages.sh` and at minimum, define the `GRAPHICS_VENDOR` variable for the host.


### Run bootstrap script
```
yadm bootstrap
```

### Reboot into desktop environment
```
reboot
```

### Clone neovim config
```
git clone git@github.com:stilesdev/init.lua ~/.config/nvim
```