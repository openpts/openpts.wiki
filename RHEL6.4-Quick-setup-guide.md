# OpenPTS 0.2.6 on RHEL6.4

## 1. Environment of this guide

    PC: Thinkpad X1 (2007-93J), Enable TPM by BIOS setup
    OS: RHEL6.4 (x86-64)
    Kernel: 2.6.32-358.11.1.el6.x86_64
    TrouSerS: trousers-0.3.6-2.el6.x86_64 (*)
    OpenSSL: openssl-1.0.0-27.el6_4.2.x86_64

## 2. Setup

Install RHEL6.4

### 2.1. Build trousers-0.3.6 package and inatall

RHRL6.4 uses trousers-0.3.4. This is old for openpts-0.2.6.
Thus, rebuild TrouSerS from Fedora17's SRPM.

    $ rpm -ivh trousers-0.3.6-2.fc17.src.rpm
    $ cd ~/rpmbuild/SPECS/
    $ rpmbuild -ba trousers.spec

Delete old version if installed

    # rpm -e trousers trousers-devel

Install trusers 
    # rpm -Uvh ../RPMS/x86_64/trousers-0.3.6-2.el6.x86_64.rpm
    # rpm -Uvh ../RPMS/x86_64/trousers-devel-0.3.6-2.el6.x86_64.rpm

### 2.2. Build openpts-0.2.6 package and install

    # yum install  automake autoconf libtool gettext gettext-devel openssl openssl-devel libxml2 libxml2-devel libuuid libuuid-devel libtnc libtnc-devel

    $ git clone https://github.com/openpts/openpts.git
    $ cd openpts
    $ sh bootstrap.sh
    $ ./configure
    $ make rpmbuild-ba

 install rpm.

### 2.2. Configuration files

SELinux policy is inadequate.
Edit /etc/selinux/config file to set permissive mode.

    SELINUX=permissive

After the change, you need reboot system to disable the SELinux enforcement.

Edit /etc/tcsd.conf file to access the BIOS eventlog.

    firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
    firmware_pcrs = 0,1,2,3,4,5,6,7

Edit /etc/ptsc.conf
    tpm.quote.type=quote2

Note) So far, OpenSSL1.0.0j can not validate the TPM_quote2 signature. please use TPM_quote.

### 2.3. Setup TSS

    # service tcsd start
    insmod: error inserting '/lib/modules/2.6.32-358.11.1.el6.x86_64/kernel/drivers/char/tpm/tpm_atmel.ko': -1 No such device

    $ iml2text
    <snip>
      76   4 0x00000005 cfa550a3b0fa6f8be76b8cf2d68be28355e57e2f [BIOS:EV_ACTION, Booting BCV Device 80h]
      77   4 0x0000000d 0f23a6830e37528883b01b79b9b629bc75de8d16 [BIOS:EV_IPL]
      78   5 0x00000004 d9be6524a5f5047db5866813acf3277892a7a30a [BIOS:EV_SEPARATOR, ffffffff]
      79   5 0x0000000e 60075570d0cc840a048d8dc37b273f070251dc2e [BIOS:EV_IPL_PARTITION_DATA]
      80   6 0x00000005 017263855c5e8b20f2896a3135b8e4652ab1e708 [BIOS:EV_ACTION, WAKE EVENT 0]
      81   6 0x00000004 d9be6524a5f5047db5866813acf3277892a7a30a [BIOS:EV_SEPARATOR, ffffffff]
      82   7 0x00000004 d9be6524a5f5047db5866813acf3277892a7a30a [BIOS:EV_SEPARATOR, ffffffff]

Now you setup the TSS successfully.

### 2.4.Take TPM ownership

    # tpm_takeownership -y -z
    # tpm_getpubek -z

### 2.5. Setup OpenPTS Collector

Initialize PTS collector

    # ptsc -i
    Sign key  location: SYSTEM
    Generate uuid: 24084826-218d-11e2-a39b-0015582d7724 
    Generate UUID (for RM): 2427488e-218d-11e2-a39b-0015582d7724 
    level 0 Reference Manifest  : /var/lib/openpts//2427488e-218d-11e2-a39b-0015582d7724/rm0.xml
    
    ptsc has successfully initialized!
    
    # ptsc -t
    selftest - OK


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
        0 24084826-218d-11e2-a39b-0015582d7724 2012-10-29-05:54:45 default@localhost:default
    -----------------------------------------------------------------------------------------
    $ openpts -v localhost
    integrity: valid

OK. Now you can attest your host/:-)

***

## 3. Files

/sys/kernel/security/tpm0/ascii_bios_measurements

/boot/config-3.6.2-4.fc17.i686

    <snip>
    CONFIG_TCG_TPM=m
    CONFIG_TCG_TIS=m
    CONFIG_TCG_NSC=m
    CONFIG_TCG_ATMEL=m
    CONFIG_TCG_INFINEON=m
    <snip>
    # CONFIG_IMA is not set
    <snip>

***
## 4. Errors
### 4.1. Can not access IML

    Oct 29 13:05:46 t60p tcsd[2479]: Starting tcsd: [  OK  ]
    Oct 29 13:05:51 t60p TCSD TCS[2484]: TrouSerS ERROR: Error opening BIOS Eventlog file /sys/kernel/security/tpm0/binary_bios_measurements: Permission denied

=> Disable SELinux

### 4.2. Can not take the TPM ownweship

    # tpm_takeownership -y -z
    Tspi_TPM_TakeOwnership failed: 0x00002004 - layer=tcs, code=0004 (4), Internal software error

    # cat /sys/class/misc/tpm0/device/owned
    0

Just rebuild the trousers from SRPM and replace with distro version. 

### 4.4. Selftest of PTS collector was failed

    # ptsc -t
        0 [QUOTE] verification of quote signature has failed.
        1 [SELFTEST] The self test failed
    selftest - fail

/var/log/massages

    Oct 29 14:58:05 t60p ptsc[12795]: iml.c:369 IML validation by FSM has failed.
    Oct 29 14:58:05 t60p ptsc[12795]: tss.c:2317 RSA_verify failed, error:0407006A:rsa    routines:RSA_padding_check_PKCS1_type_1:block type is not 01
    Oct 29 14:58:05 t60p ptsc[12795]: tss.c:2318    rsa routines
    Oct 29 14:58:05 t60p ptsc[12795]: tss.c:2319    RSA_padding_check_PKCS1_type_1
    Oct 29 14:58:05 t60p ptsc[12795]: tss.c:2320    block type is not 01
    Oct 29 14:58:05 t60p ptsc[12795]: ir.c:2875 ---------------------------------------------------------------------------
    Oct 29 14:58:05 t60p ptsc[12795]: ir.c:2876 BAD QUOTE DATA!!!  BAD QUOTE DATA!!!  BAD QUOTE DATA!!!  BAD QUOTE DATA!!!
    Oct 29 14:58:05 t60p ptsc[12795]: ir.c:2877 ---------------------------------------------------------------------------
    Oct 29 14:58:05 t60p ptsc[12795]: ptsc.c:917 selftest - fail

Please use TPM_Quot in stead of TPM_Quot2.
Modify /etc/ptsc.conf.

    tpm.quote.type=quote

### 4.5. Failed to init verifier

    $  openpts -i localhost
    enroll was failed, rc = 58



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
