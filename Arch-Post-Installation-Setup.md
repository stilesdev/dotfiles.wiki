# Post-Installation Setup
Steps to follow after completing system setup in [Arch Linux Installation](Arch-Installation).

## Desktop Setup
Note: Make sure Yubikey is plugged in for later GPG configuration.

### Install yay AUR helper
```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### Install vcsh
```
yay -S vcsh
```

### Remove default bash files to avoid conflict when cloning dotfiles
```
rm ~/.bashrc ~/.bash_profile
```

### Clone base dotfiles repository
```
vcsh clone https://github.com/stilesdev/dotfiles.git base
```

### Run base bootstrap script
```
./.bootstrap/base
```

### Clone cli dotfiles repository
```
vcsh clone https://github.com/stilesdev/dotfiles-cli.git cli
```

### Run cli bootstrap script
```
./.bootstrap/cli
```

### Clone gui dotfiles repository
```
vcsh clone https://github.com/stilesdev/dotfiles-gui.git gui
```

### Configure settings in gui bootstrap script if this is a new machine
```
vim .config/.bootstrap/gui
```

Add/edit entries in the case statement just below the package lists for the new hostname.

### Run gui bootstrap script
```
./.bootstrap/gui
```

## Manual Installations

* [PrivateInternetAccess](https://www.privateinternetaccess.com/installer/download_installer_linux)
```
tar -xzf pia*.tar.gz
./pia-*-installer-linux.sh
```

## Mounting Network Shares
Create files with authentication details as described here: [Storing share passwords](https://wiki.archlinux.org/index.php/samba#Storing_share_passwords)

Create systemd units as described here: 
[Automatic mounting](https://wiki.archlinux.org/index.php/samba#As_systemd_unit)
