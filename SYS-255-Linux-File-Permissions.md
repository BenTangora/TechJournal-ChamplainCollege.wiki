## File and User Permissions
### Users
* add user account: adduser [user_name]
* set password: passed [user_name]

### Add Groups
* Add Group: groupadd [group_name]
* Add to group: user addmod -aG [group_name] [user_name]

### Set Owners
* Set Owner: Chown [user_name] [file_name[
* Set Group: chgrp [group_name] [file_name]

### Permissions
* Change Permissions: CHMOD [method] [file_name]
   * Method: 
      * either (u)ser, (g)roup, or (o)thers. +/- RWX
      * 7 = RWX, 6 = RW, 5 = RX, 4 = R.
