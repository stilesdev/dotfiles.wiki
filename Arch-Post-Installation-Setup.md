# Post-Installation Setup #
Steps to follow after completing system setup in [Arch Linux Installation](Arch-Installation).

## Desktop Setup ##
Note: Make sure Yubikey is plugged in for later GPG configuration.

### Install yay AUR helper ###
```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### Install yadm (Yet Another Dotfiles Manager) ###
```
yay -S yadm
```

### Remove default .bashrc to avoid conflict when cloning dotfiles ###
```
rm ~/.bashrc
```

### Clone this dotfiles repository ###
```
yadm clone https://github.com/stilesdev/dotfiles.git --no-bootstrap
```

### Configure settings in bootstrap script if this is a new machine ###
```
vim .config/yadm/bootstrap
```

Add/edit entries in the case statement just below the package lists for the new hostname.

### Run bootstrap script
```
yadm bootstrap
```

## Manual Installations ##

* [PrivateInternetAccess](https://www.privateinternetaccess.com/installer/download_installer_linux)
```
tar -xzf pia*.tar.gz
./pia-*-installer-linux.sh
```

## Synergy Configuration ##
Start `synergy`, enter license key, enter server hostname, and accept SSL certificate. Repeat as root to allow Synergy to run before login.

## Mounting Network Shares ##
Create files with authentication details as described here: [Storing share passwords](https://wiki.archlinux.org/index.php/samba#Storing_share_passwords)

Create systemd units as described here: 
[Automatic mounting](https://wiki.archlinux.org/index.php/samba#As_systemd_unit)
