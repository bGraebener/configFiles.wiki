global config file location: /etc/xdg/awesome/rc.lua  
local config file location: ~/.config/awesome/rc.lua  

global themes: /usr/share/awesome/themes  
local themes: ~/.config/awesome/themes  

## To auto start apps
add app to end of `~/.config/awesome/autorun.sh`  

## Rename Tabs
edit following entry:  
`awful.tag({ "Browser", "Terminal", "Files", "IDE",  "Music", "6" }, s, awful.layout.layouts[1])`  

## Add Shortcuts
edit following entry:  
`globalkeys = gears.table.join`  

## Wallpaper
add to `theme.wallpaper`in themes file  