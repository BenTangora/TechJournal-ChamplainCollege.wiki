## Securing SSH
1. Login in as an admin
2. Open the ssh config file using vi /etc/ssh/sshd_config
3. Change the option/line "PermitRootLogin" to "no"
4. use :w and :q to save and exit.
5. restart ssh with systemctl restart sshd