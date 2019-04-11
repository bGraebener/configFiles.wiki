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
`pacman -Ss <package names ...>
or
`pacman -Ss <regexp>

get more info
`pacman -Si <package name>`

### Cleaning the cache
#### To remove old packages that are not installed
`pacman -Sc` 
or to clean cache completely
`pacman -Scc`
