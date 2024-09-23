## Process
1. Install DHCP and rsyslog
   * In a command line/console enter: sudo dnf install dhcp-server
   * Enter Yes and install
   * In the command line/console enter: sudo dnf install rsyslog
   * Enter Yes and install

2. Configure DHCP
   * vi /etc/dhcp/dhcpd.conf
   * default-lease-time 3600;
   * max-lease-time 14400;
   * subnet 10.0.5.0 netmask 255.255.255.0 {
        option routers 10.0.5.2;
        option subnet-mask 255.255.255.0;
        option domain-name "benjamin.local";
        option domain-name-servers 10.0.5.5;
        range 10.0.5.100 10.0.5.150;
   * save and exit using :w and :q 
   * enable it to run at start: systemctl enable dchpd
   * start DHCP by running systemctl start dhcpd
3. Configure Firewall to work with DHCP
   * firewall-cmd --add-service=dhcp --permanent
   * firewall-cmd --reload
   * firewall-cmd --list-all
4. Windows 10 DHCP Set up
   * Log into wks01
   * Under IPv4 settings, set Obtain IP address and Obtain DNS server address to both be automatic
   * launch powershell and run ipconfig /release, ipconfig /renew, ipconfig /all