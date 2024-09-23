## File and User Permissions
### Users
* add user account: adduser [username]
* set password: passed [username]

### Add Groups
* Add Group: groupadd [group_name]
* Add to group: user addmod -aG [group_name] [username]

### Permissions
* Set Owner: Chown [username]
* Change Permissions: CHMOD [method] [file_name]
   * Method: 
      * either (u)ser, (g)roup, or (o)thers. +/- RWX
      * 7 = RWX, 6 = RW, 5 = RX, 4 = R.
