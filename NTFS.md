* Mount from Kali VM
    * `$ sudo mkdir /mnt/cifs`
    * `$ sudo mount -t cifs //sitatunga.mssi-lab.isi.jhu.edu/shared -o username=<MSSI-LAB-USERNAME-HERE> /mnt/cifs`

# Notes
* Copy large files using `$ sudo rsync -av --progress <SOURCEFILENAME> /mnt/cifs/nwsec`