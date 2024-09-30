## Process:
1. In PfSense, select the firewall VM:
    * Add another network adapter
    * Set Adapter 1 to WAN and Adapter 2 to LAN-first.last
    * Power on the machine
    * Launch a web console to the machine
2. In the web console:
    * Enter 1 to assign interfaces to LAN and WAN
    * Validate MAC Addresses
    * Don't configure VLANs
    * WAN = em0, LAN = em1
    * Proceed back to the console
3. In the web console:
    * Enter 2 to configure the IP addresses
    * Set Up WAN
      * No DHCP
      * IP and upstream from the list, 24bit subnet
      * no IPV6
    * Set Up LAN
      * No DHCP
      * LAN of 10.0.5.2, 24bit subnet
      * No upstream
    * Complete and Exit Console
4. In PfSense:
    * Set Workstation Network adaptor to LAN
    * Turn on and connect to the Workstation
5. On Workstation
    * Sign in
    * Rename PC to wks01-first.last
      * First name = real first name
    * Create Local Admin
      * lusrmgr.msc and create new account
      * Never expire and Admin group
6. In new user
    * In Control Panel > Network > Adapter:
      * IP: 10.0.5.100
      * Set subnet mask to 255.255.255.0
      * Default Gateway: 10.0.5.2
      * Prefered DNS: 10.0.5.2
    * Open google and go to https://LAN-IP-ADDR
      * Log into pfsense
      * Complete wizard
        * Hostname: fw1-first
        * Domain: first.local
        * Primary: 8.8.8.8, Secondary: 1.1.1.1
        * Uncheck 1918
   


