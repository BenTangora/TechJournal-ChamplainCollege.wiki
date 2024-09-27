* Users + Groups + Computers == objects == AD
    * Schema: What’s it for?
        * It’s a map/design
    * Domain Controllers replicate data - why?
    * What’s OU (Organizational Unit)
    * What’s a SID (Security Identifier)
* Domain (cyber.local) (Like a folder)
    * OU (cyber) (Like a folder)
        * Sub OU (Workstations) (Like a folder)
            * Objects (individual machines)
* SIDS
    * Default SIDS:
        * 500 = Admin
        * 501 = Guest
* Group Policy
    * Group Policy Objects (GPOs) are assigned to OUs that contain users or computers in them
        * GPOs are applied with:
            * Computer Settings prior to login screen
            * User Settings
    * In every AD domain, there are 2 default GPOs:
        * Default domain:
            * Affects every object in the domain
        * Default Domain Controler Policy
            * Affects every Domain Controller in the domain.
    * Utilities
        * Group Policy Management GUI: edits group policy on a server to apply to other machines
        * GPEDIT: Edits