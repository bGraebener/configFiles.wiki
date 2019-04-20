## Users

`useradd -G <groups...> <username>` - add a new user  
`passwd <username>` - assign password  

`usermod <username>` - edit existing user  
`usermod -a -G <groupname>` - add the list of groups to the user without removing existing groups  

`userdel <username>` - remove a user  
 

## Groups
`groups` - list current users groups   
`groupadd <groupname>` - add a new group   
`groupdel <groupname>` - removes a group  


## Change ownership
`chown <newowner> file` - changes the owner of the file  
`chown <newowner>:<newgroup> file` - changes the owner and the group of the file
