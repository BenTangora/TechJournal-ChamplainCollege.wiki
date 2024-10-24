Linux Domain Join
##Process
1. Install Realmd and its required packages
   * Run: dnf install samba samba-common oddjob oddjob-mkhomedir sssd krb5-workstation adcli
   * Restart any processes you might need to
2. Configure Realmd
   * Run: sudo nano etc/krb5.conf
   * Change example.com information to what it is meant to be
   * Save
3. Join Domain
   * Run: realm join --user=yourusername@YOURDOMAIN yourdomain
       * MAKE SURE DOMAIN FOR USER IS CAPITALIZED I WASTED HOURS ON THIS
   * Login
   * Restart if needed
4. Profit
