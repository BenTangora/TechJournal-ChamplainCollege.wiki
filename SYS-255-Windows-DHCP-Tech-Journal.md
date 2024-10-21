Setting up and Installing DHCP on FS01
##Process
1. Install DHCP
   1. Windows Server Manager > Manager > Add Roles and Features
   2. Uses these:
      * Installation Type: Role-Based
      * Server name: FS01
      * Server Roles: DCHP Server
   3. Add Server to Domain
   4. Any additional steps and then close the window
2. Install Remote Server Manager
   1. Right-click AD01 > Add Roles and Features
   2. Use these:
      * Installation: Role-Based
      * Server Name: AD02
      * Features: Remote Server Admin Tools > DHCP Server
   3. Wait for completion and close the window
3. Configure DNS
   1. Right-click FS01 > DHCP Manager
   2. FS01 > IPv4 > new scope
   3. Create new scope:
      * Starting: 10.0.5.100
      * Ending: 10.0.5.150
      * length: 24
      * Subnet Mask: 255.255.255.0
      * Yes, I want to configure now:
      * Default Gateway of 10.0.5.2
      * Add DNS (AD02-Benjamin, 10.0.5.6)
      * Activate Now
4. Check DNS
   1. On WKS01 run:
      * ipconfig /release
      * ipconfig /renew
      * ipconfig /all