# Auto Install
Auto Install is a set of scripts which completely setup a new system.  
The purpose is to make my OS installation completely reproducible.  

This project will most likely get split into a separate repository after the 
planning phase.  

Possible project names:

- Void Bootstrap

# Table Of Contents
- [Design](#design)
- [Modules](#modules)

# Design
Modules will be stored in folders prefixed with numbers. They will be executed 
in ascending order.  

Each module should have an AutoMake `./configure` script. Along with the 
following Make targets:

- `install`: Perform actions to install module features on system
- `verify`: Verify module has been completed

# Modules
1. Disk
	- Partitions
	- Encryption
		- Secure Erase
		- DM Crypt Luks Container
	- FStab
2. Linux Install
	- Network
	- Mirrors
	- Locale
	- Time
		- Timezone
		- NTP
	- Hostname
	- Base
	- Bootloader
	- Update firmware
	- [Reboot]
3. Shell
	- Git
	- Dotfiles
	- Zsh
	- TMux
	- GPG
	- NVim
		- Deoplete
	- [Mosh](https://mosh.org/)
4. X
	- X
	- Fonts
		- Hack
		- Roboto
		- Nerd fonts
	- Alacrity
	- Bspwm
	- Sxhkd
	- Dmenu
	- Locker
	- Polybar
	- [Some Dock]
5. Drivers
	- Yubikey
	- Ltunify (Wireless mice)
	- NTFS
6. Dev Env
	- Languages
		- Go
		- Godebug
		- Python
			- 3.x.x
			- Virtual env
		- NodeJs
		- Android
			- Studio
			- NDK
			- SDK
		- Flutter
	- Tools
		- Rkt
		- GCloud CLI
		- DNSUtils
		- HTTPie
		- Drone CLI
7. Applications
	- Utils
		- Wget
		- Recordmydesktop
		- Scrot
		- HTop
		- Aspell (spell checker)
		- NCDU (disk usage)
		- Jq
	- Full Apps
		- Firefox
		- Spotify
		- Keybase
		- Signal
		- Slack
		- Whatsapp
		- Jupyter Lab
		- Discord
