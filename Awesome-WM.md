config file location: /etc/xdg/awesome/rc.lua  
themes: /usr/share/awesome/themes  

## Rename Tabs
edit following entry:  
`awful.tag({ "Browser", "Terminal", "Files", "IDE",  "Music", "6" }, s, awful.layout.layouts[1])`  

## Add Shortcuts
edit following entry:  
`globalkeys = gears.table.join`  