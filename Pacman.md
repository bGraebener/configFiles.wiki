**config location**: /etc/pacman.conf  
**mirrorlist location**: /etc/pacman.d

#### 
`pacman -S <package name 1> <package name 2>` - install packages or groups  

`pacman -R <package name 1> <package name 2>` - removes packages  
`pacman -Rs <package names ...>` - removes packages and unneeded dependencies   
`pacman -Rcns <package names ...>` - removes with backup and configuration files  

`pacman -Rns $(pacman -Qtdq)` - removes orphaned packages  

`checkupdates` - check for updates  

`pacman -Su` - updates a single package

`pacman -Syu` - complete system update

### Searching for packages
>for remote repositories use -S  
for local packages use -Q

`pacman -[SQ]s <package names ...>`  
or  
`pacman -[SQ]s <regexp>`

`pacman -[SQ]i <package name>` - get package info

`pacman -Qqe`- list all installed packages

#### To remove old packages that are not installed
`pacman -Sc`  
or to clean cache completely  
`pacman -Scc`  
or  
`paccache -r`- removes all but three last package version

## AUR
1. make dir
1. download with wget
1. extract with tar
1. `makepkg -srî` - builds and installs package and removes dependencies after successful installation
