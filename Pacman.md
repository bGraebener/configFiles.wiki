# Pacman

#### Installing packages or groups: 
`pacman -S <package name 1> <package name 2>`

#### Removing packages:
`pacman -R <package name 1> <package name 2>`

#### To remove all unneeded dependencies
`pacman -Rs <package names ...>` 

### Updating
#### To update a single package
`pacman -Su`

#### To update all packages and repo info
`pacman -Syu`

### Searching for packages
>for remote repositories use -S  
for local packages use -Q

`pacman -[SQ]s <package names ...>`  
or  
`pacman -[SQ]s <regexp>`

#### get more info
`pacman -[SQ]i <package name>`

### Cleaning the cache
#### To remove old packages that are not installed
`pacman -Sc`  
or to clean cache completely  
`pacman -Scc`
