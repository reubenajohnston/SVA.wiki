* SVA-GHIDRA (`sva-ghidra.mssi-lab.isi.jhu.edu`, port `13100`) server specs
    * 2 CPU
    * 200 GB hard disk
    * 8 GB RAM
    * Ubuntu 20.04.1 live server with apt packages: xinit, net-tools, xfce4, xfce4-goodies, tightvncserver, firefox
    * Access is via ssh or vnc; for vnc to work, there must be no other xfce sessions (i.e., all vsphere console sessions must be logged out)
* Binaries are available at `https://ghidra-sre.org`
* Install documentation
    * `https://ghidra-sre.org/InstallationGuide.html`
    * Ghidra installation directory (e.g., `/opt/ghidra/ghidra_9.2_PUBLIC`): `.../server/svrREADME.html`
* Install Oracle JDK
    * `$ sudo mkdir -p /usr/java && cd /usr/java`
    * `$ sudo tar -xvf ~/Downloads/jdk-11.0.9_linux-x64_bin.tar.gz`
    * Add the following to `/root/.bashrc`
`export JAVA_HOME="/usr/java/jdk-11.0.9"
PATH="$PATH:$JAVA_HOME/bin"`
* Install Ghidra 
    * `$ sudo mkdir -p /opt/ghidra && cd /opt/ghidra`
    * `$ sudo unzip ~/Downloads/ghidra_9.2_PUBLIC_20201113.zip`
    * Append the following to `/root/.bashrc` line modifying PATH
`PATH="$PATH:/opt/ghidra/ghidra_9.2_PUBLIC:/opt/ghidra/ghidra_9.2_PUBLIC/server"`
    * `$ sudo su`
    * `# svrInstall`
* Stop the server: `# ghidraSvr stop`
* Start the server: `# ghidraSvr start`
* Check status of the server: `# ghidraSvr status`
* Increase password timeout (-e0 is does not expire) by editing /opt/ghidra/ghidra_9.1_PUBLIC/server/server.conf
  ```
  wrapper.app.parameter.1=-a0
  wrapper.app.parameter.2=-e0
  wrapper.app.parameter.3=${ghidra.repositories.dir}
  ```
    * Note, default password timeout is 1 day.  If a password expires, you have to reset that user's password using `# svrAdmin -reset <USERNAME>`
    * The default password is `changeme`
* Add users via: `# svrAdmin -add <USERNAME-TO-ADD>
* Create shared projects from ghidra by specifying sva-ghidra.mssi-lab.isi.jhu.edu and port 13100
* Update access lists for shared projects from ghidra by selecting Project->Edit Project Access List, when logged in as an administrator to it
* **Todo**: need to create automated backups of the repositories folder; the server should be stopped when backing up /opt/ghidra/ghidra_9.2_PUBLIC/repositories
