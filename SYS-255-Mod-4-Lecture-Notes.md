## Life Without DHCP

* Manual assignment of IP addresses for all hosts, not just servers
* Some hosts don’t need static/permanent addresses (workstations)
* Accounting and IP reconciliation (big spreadsheets)
* Inability to auto-configure new hosts

How it works (D.O.R.A):

67/UDP = Destination port of the server

68/UDP = Destination port of the client



1. DHCP Discovery
    1. Broadcast
2. DHCP Offer: 10.0.5.100?
    2. Unicast
3. DHCP Request
    3. Broadcast: yes please.
4. DHCP ACK: You got it!
    4. Unicast

Key Words:



* Scope
    * Range of IPs a DHCP server can lease out
* Lease
    * Temp assignment of IP for DHCP client, managed by DHCP server
    * T1 = 50% of lease, T2 = 87.5% of lease.
    * T = test if the server needs the IP address back.
* BOOTP
    * Older protocol which DHCP replaces w/extra features
        * Leases
        * Network settings/options

DHCP Lab



* Install and configure the DHCP Server
* Reconfigure wks-1 to add a DHCIP client

Securing SSH:

	Ports 22:



* Remote using SSH as ROOT is just asking for trouble since it’s usually a “Top 5” target for remote attacks
* OBJ: Disable Remote SSH Access
    * Show logs on DHCP01 proving that the root can no longer remote via SSH.
    * Identify Root’s User ID & how that relates to its login

Linux File Permissions:



* Every OS has file permissions, fortunately, Linux is not that hard at all.
* There are 3 user based Permission Groups
    * Owner → applies only to the Owner of the file or directory
    * Group → applies only to the Group that has been assigned to a file or directory
    * All Users → applies to All Other Users on the OS
    * All Users are the biggest headache for security.
* - RWXRWXRWX (NIGHTMARE NIGHTMARE NIGHTMARE)