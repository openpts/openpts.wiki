# OpenPTS 0.2.6 on RHEL6.5

UNDER CONSTRUCTION!!

Limitation (TODO)
* 

## 1. Environment of this guide

    VMM: VirtualBox 4.3.10 (OSX)
    OS: RHEL6.5 (x86-64)
    Kernel: 2.6.32-358.11.1.el6.x86_64
    TPM Emulator:  
    TrouSerS: trousers-0.3.6-2.el6.x86_64 (*)
    OpenSSL: openssl-1.0.0-27.el6_4.2.x86_64

## 2. Setup

Install RHEL6.5(x86_64) on VirtualBox

### 2.1. TPM Emulator

    $ svn checkout svn://svn.berlios.de/tpm-emulator/trunk tpm-emulator
    $ cd tpm-emulator
    $ ./build.sh
    $ su
    # make -C ./build install

    # modprobe tpmd_dev
    # ls -l /dev/tpm*
    crw-rw---- 1 root tss  10, 224 Sep  2 06:31 /dev/tpm
    lrwxrwxrwx 1 root root       3 Sep  2 06:31 /dev/tpm0 -> tpm


    # tpmd -d clear
    tpmd.c:390: Info: starting TPM Emulator daemon (1.2.0.7-464)
    tpmd.c:93: Info: parsing options
    tpmd.c:100: Debug: debug mode enabled
    tpmd.c:145: Debug: startup mode = 'clear'
    tpmd.c:198: Info: installing signal handlers
    tpmd.c:220: Info: daemonizing process



### 2.1. Build TSS and OpenPTS

### 2.1.1. trousers-0.3.6

RHRL6.4 uses trousers-0.3.4. This is old for openpts-0.2.6.
Thus, rebuild TrouSerS from Fedora17's SRPM.

    $ wget http://ftp.riken.jp/Linux/fedora/releases/17/Everything/source/SRPMS/t/trousers-0.3.6-2.fc17.src.rpm
    $ rpm -ivh trousers-0.3.6-2.fc17.src.rpm
    $ cd ~/rpmbuild/SPECS/
    $ rpmbuild -ba trousers.spec

Delete old version if installed

    # rpm -e trousers trousers-devel

Install trusers 
    # rpm -Uvh ../RPMS/x86_64/trousers-0.3.6-2.el6.x86_64.rpm
    # rpm -Uvh ../RPMS/x86_64/trousers-devel-0.3.6-2.el6.x86_64.rpm

### 2.1.2. tpm-tools-1.3.7

    # yum install opencryptoki-devel

    $ wget http://ftp.riken.jp/Linux/fedora/releases/17/Everything/source/SRPMS/t/tpm-tools-1.3.7-2.fc17.src.rpm
    $ rpm -ivh tpm-tools-1.3.7-2.fc17.src.rpm
    $ cd ~/rpmbuild/SPECS/
    $ rpmbuild -ba tpm-tools.spec

Install tpm-tools 
    # rpm -Uvh ../RPMS/x86_64/tpm-tools-1.3.7-2.el6.x86_64.rpm

### 2.1.3. tpm-quote-tools-1.0.1

    $ wget http://ftp.riken.jp/Linux/fedora/releases/17/Everything/source/SRPMS/t/tpm-quote-tools-1.0.1-2.fc17.src.rpm
    

### 2.1.4. openpts-0.2.6

    # yum install  automake autoconf libtool gettext gettext-devel openssl openssl-devel libxml2 libxml2-devel libuuid libuuid-devel libtnc libtnc-devel

    $ git clone https://github.com/openpts/openpts.git
    $ cd openpts
    $ sh bootstrap.sh
    $ ./configure
    $ make rpmbuild-ba

 install rpm.

### 2.2. Configuration files

### 2.2.1. SELinux

SELinux policy is inadequate.
Edit /etc/selinux/config file to set permissive mode.

    SELINUX=permissive

After the change, you need reboot system to disable the SELinux enforcement.

### 2.2.2. TSS
Edit /etc/tcsd.conf file to access the BIOS eventlog.

    firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
    firmware_pcrs = 0,1,2,3,4,5,6,7

### 2.2.3. securityfs
Edit /etc/fstab
    securityfs      /sys/kernel/security    securityfs      rw,relatime     0 0

Mount securityfs
    # mount securityfs
    # ls /sys/kernel/security/tpm0/

### 2.2.4. OpenPTS
Edit /etc/ptsc.conf
    tpm.quote.type=quote2

Note) So far, OpenSSL1.0.0j can not validate the TPM_quote2 signature. please use TPM_quote.

### 2.3. Start TSS

    # service tcsd start
    insmod: error inserting '/lib/modules/2.6.32-358.11.1.el6.x86_64/kernel/drivers/char/tpm/tpm_atmel.ko': -1 No such device

    $ tpm_version
      TPM 1.2 Version Info:
      Chip Version:        1.2.13.8
      Spec Level:          2
      Errata Revision:     3
      TPM Vendor ID:       STM 
      Vendor Specific data: 48
      TPM Version:         01010000
      Manufacturer Info:   53544d20
    $ iml2text
    <snip>
     Idx PCR       Type    Digest                                EventData
    -----------------------------------------------------------------------
       0   0 0x00000008 ef1c376cf096ea43c4f677a722592340c58bf1ed [BIOS:EV_S_CRTM_VERSION]
       1   0 0x00000007 d4394d0fdd4f4c3c25b7c2424765da5ab9e43970 [BIOS:EV_S_CRTM_CONTENTS]
       2   0 0x00000001 a9b6563079817b44168afc1bda5f81f9589177fc [BIOS:EV_POST_CODE(EV_CODE_NOCERT)]
    <snip>

Now you setup the TSS successfully.

### 2.4.Take TPM ownership

    # tpm_takeownership -y -z

### 2.5. Setup OpenPTS Collector

Initialize PTS collector

    # ptsc -i
    Sign key  location: SYSTEM
    Generate uuid: 61cc7ece-25ed-11e3-a957-0022cfe533b8 
    Generate UUID (for RM): 620f6194-25ed-11e3-a957-0022cfe533b8 
    level 0 Reference Manifest  : /var/lib/openpts//620f6194-25ed-11e3-a957-0022cfe533b8/rm0.xml
    
    ptsc has successfully initialized!
    
    # ptsc -t
    selftest - OK

Run PTS collector as service

    # service ptsc start

OK, your PTS collector is ready.

### 2.6. Setup SSH

Collector side

    # service sshd start
    # usermod -a -G ptsc foo
    # chgrp ptsc -R /var/lib/openpts

Verifier side

    $ ssh-keygen -t rsa
    $ ssh-copy-id foo@hostname

This example use collector and verifier on the same host.

    $ ssh-copy-id foo@localhost

### 2.7. Setup OpenPTS Verifier

 (on the same host)

    $ openpts -i localhost
    $ openpts  -D
      ID  UUID                                 date(UTC)          port port(ssh)  (username@)hostname
    -----------------------------------------------------------------------------------------
        0 61cc7ece-25ed-11e3-a957-0022cfe533b8 2013-09-25-14:18:42 default@localhost:default
    -----------------------------------------------------------------------------------------
    $ openpts -v localhost
    integrity: valid

OK. Now you can attest your host/:-)

   $ openpts localhost

***
## 3. Files

/sys/kernel/security/tpm0/ascii_bios_measurements

/boot/config-2.6.32-358.el6.x86_64

    <snip>
    CONFIG_TCG_TPM=y
    CONFIG_TCG_TIS=y
    CONFIG_TCG_NSC=m
    CONFIG_TCG_ATMEL=m
    CONFIG_TCG_INFINEON=m
    <snip>
    CONFIG_IMA=y
    CONFIG_IMA_MEASURE_PCR_IDX=10
    CONFIG_IMA_AUDIT=y
    CONFIG_IMA_LSM_RULES=y
    <snip>

***
## 4. Errors

### 4.1. Error messages by PTS collector

/var/log/massages

    Sep 25 23:18:42 munetoh-x1c ptsc[17700]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:18:42 munetoh-x1c ptsc[17700]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:18:42 munetoh-x1c ptsc[17700]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:18:42 munetoh-x1c ptsc[17700]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:18:43 munetoh-x1c ptsc[17700]: collector.c:532 ptsc has successfully initialized!
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: iml.c:369 IML validation by FSM has failed.
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: fsm.c:1199 no trans
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: fsm.c:1064 updateFsm() - updateFsm push was fail
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: iml.c:727 flashSnapshot - updateFsm fail, rc = 205
    Sep 25 23:19:04 munetoh-x1c ptsc[17715]: ptsc.c:908 selftest - OK

Update validation models (models/*.uml).

***
## 5. Misc.

### 5.1. Build trousers with debug flag

    # yum install rpm-build libtool openssl-devel
    $ yumdownloader --source trousers
    $ rpm -ivh trousers-0.3.9-1.fc17.src.rpm
    $ cd ~/rpmbuild/SPECS

Modify trousers.spec file 

    %configure --with-gui=openssl --enable-debug

    $ rpmbuild -ba trousers.spec
    # rpm -ivh --force ../RPMS/i386/trousers-0.3.9-1.fc17.i386.rpm

To suppress the verbose messages.

    $ export TSS_DEBUG_OFF=1

### 5.2. Debug validation models
The model is written by XML (UML:XMI). You can generate a state diagram of them.

    $ make png

Then check the IML (dump by iml2text) with the state diagrams.
If your BIOS or UEFI is not supported by the model. please submit the new issue with the IML. we will update the model to support your PC or Server.