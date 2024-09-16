## Setting up a Linux Machine
## Process:
1. Config network
   * Connected to LAN, not WAN.
   * Turn on and connect to the machine
   * Launch nmtui
2. In nmtui
   * Edit a connection
   * Edit
   * Set IPv4
      * Manual Configuration
      * Address is 10.0.5.4/24
      * Gateway is 10.0.5.2
      * DNS Server is 10.0.5.5
      * Search Domain is yourname.local
   * navigate back to main page
   * Set Hostname to dhcp01-yourname.
   * Exit nmtui
3. Users
   * adduser "name" to add a user
   * passwd "name" to set password
   * usermod -ag wheel "name" to promote to wheel (admin)

