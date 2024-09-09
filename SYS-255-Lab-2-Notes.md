## Process:
1. In pfsense on AD01:
   * Configure network adapter to LAN.
   * Turn on machine
1.1 Turn on FW01
2. Connect to AD01:
   * Use defaults and skip the product key. Use a good admin password.
3. Launch Server Manager:
   * IEESC: On
   * Configure network:
      * Set IPv4 settings to:
           * IP Address: 10.0.5.5
           * Netmask: 255.255.255.0
           * Gateway: 10.0.5.2
           * DNS: 10.0.5.2
      * Make it discoverable and private
           * Settings can glitch out, use gpedit.msc if needed.
   * Configure Firewall to Private: On
   * Set computer name to ad01-benjamin
4. Test:
   * ping google.com and make sure everything is correctly configured.
5. Install ADDS Role:
   * Local Server > Manage > Add Roles and Features
      * Default Unless specified below:
          * Pick Active Directory Domain Services
          * Check includes management tools
          * Choose restart destination server
6. Promote Server:
   * Create new forest
   * first.last
   * Will reboot
7. Add DNS Records:
   * Select Forward Lookup Zone
      * Add fw01 machine to FLZ
         * IP is 10.0.5.2
8. Reverse DNS:
   * Add reverse DNS lookup
      * Network ID of 10.0.5
   * Create new pointers
      * Go to FLZ and toggle UPDATE PTR and apply (on to off to on)
9. Create Domain Users
   * In AD DS
      * AD01 > Active Directory Users
      * New User
         * Admin Creation
            * (adm) in the full name and -adm in logon name
            * Add to Domain Admins Group
         * Stand Creation
           * no adm and no groups.
10. Wks joining yourname.local
   * Update preferred DNS server on wks to 10.0.5.5
   * Joining Domain:
      * Control Panel > System and Security > System > Properties > Change
      * Select Domain and enter the domain name (firstname)
      * Log in with Domain admin info
   * Message will display upon completion

