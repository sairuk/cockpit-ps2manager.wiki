# Ideas
Nothing is to be considered a committment

* Provide on device management in conjunction with 
    * OpenPS2Loader
        * [pfsfuse](https://github.com/ps2homebrew/pfsshell)
        * network block device (nbd)
    * (x)LauncheElf
        * curlftpfs
    * older tools (?) HDLoader
        [hdldump](https://github.com/gerard/hdldump)

* Default to RetroNAS PS2 iso store locations
    * Allow user to configure locations

* Need UI to input
    * IP Address
    * Network Block Device (can we detect this?)
    * PS2 User/Pass for ftp access

* Memory card management through (x)LaunchElf FTP(?)
    * Drop memcards in a separate dir and provide an interface to upload/download
    * What memory card libs are available to interface with?
        * [mymcplus](https://sr.ht/~thestr4ng3r/mymcplus/) (?)