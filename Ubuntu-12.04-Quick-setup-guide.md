CAUTION) This document is still a work in progress.

# OpenPTS 0.2.6 on Ubuntu 12.04

## 1. Environment of this guide

Env 1)

    PC: Thinkpad X200s (2007-93J)
    OS: Ubuntu 12.04 (amd64)
    Kernel: 3.2.0-38-generic
    TrouSerS: 0.3.7-2ubuntu1.1
    OpenSSL: 1.0.1-4ubuntu5.7

Env 2)

    PC: Intel DQ77KB
    OS: Ubuntu 12.04 (amd64)
    Kernel: 3.5.0-39-generic
    TrouSerS: 0.3.7-2ubuntu1.1
    OpenSSL: 1.0.1-4ubuntu5.10

## 2. Setup

Install Ubuntu 12.04 LTS

### 2.0. Install required packages

    $ sudo apt-get install automake autoconf libtool cvs fakeroot
debhelper gettext trousers libtspi-dev tpm-tools libxml2 libxml2-dev
libuuid1 uuid-dev autopoint uuid libossp-uuid16

### 2.1. Build and install openpts

    $ git clone https://github.com/openpts/openpts.git
    $ cd openpts/
    $ sh ./bootstrap.sh
    $ ./configure
    $ make dpkg-buildpackage
    $ sudo dpkg -i ../openpts_0.2.6_amd64.deb


    $ sudo groupadd -r ptsc
    $ sudo usermod -a -G ptsc yourname

### 2.2. Setup TSS

OpenPTS access the BIOS eventlog through TSS. By default TSS is not configured to access the BIOS eventlog.

### 2.2.1. Configuration files

Edit /etc/tcsd.conf file to access the BIOS eventlog.

    firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
    firmware_pcrs = 0,1,2,3,4,5,6,7
    tpm.quote.type=quote

Note) So far, OpenSSL1.0.X can not validate the TPM_quote2 signature. please use TPM_quote.


### 2.2.2. Workaround a permission problem of BIOS IML file
 
Add "/bin/chown tss /sys/kernel/security/tpm0/binary_bios_measurements" to the init script, /etc/init.d/trousers. e.g.:

    --- /etc/init.d/trousers.org	2013-03-25 13:30:37.295297423 +0900
    +++ /etc/init.d/trousers	2013-03-25 13:34:00.144303298 +0900
    @@ -35,6 +35,11 @@
     			exit 0
     		fi
     
    +           if [ -e /sys/kernel/security/tpm0/binary_bios_measurements ]
    +		then
    +                        /bin/chown tss /sys/kernel/security/tpm0/binary_bios_measurements
    +           fi
    +
     		start-stop-daemon --start --quiet --oknodo --pidfile /var/run/${NAME}.pid --user ${USER} --chuid ${USER} --exec ${DAEMON} -- ${DAEMON_OPTS}
     		RETVAL="$?"
     		log_end_msg $RETVAL

### 2.2.3. Restart TSS

Restart tcsd and check the access to the BIOS eventlog through TSS.

    $ sudo /etc/init.d/trousers restart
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


### 2.3.Take TPM ownership

    # tpm_takeownership -y -z
    # tpm_getpubek -z

### 2.4. Setup OpenPTS Collector

Initialize PTS collector

    $ sudo ptsc -i
    Sign key  location: SYSTEM
    Generate uuid: 24084826-218d-11e2-a39b-0015582d7724 
    Generate UUID (for RM): 2427488e-218d-11e2-a39b-0015582d7724 
    level 0 Reference Manifest  : /var/lib/openpts//2427488e-218d-11e2-a39b-0015582d7724/rm0.xml
    
    ptsc has successfully initialized!
    
    # ptsc -t
    selftest - OK


OK, your PTS collector is ready.

### 2.5. Setup SSH

Collector side

    # service sshd start
    # usermod -a -G ptsc foo
    # chgrp ptsc -R /var/lib/openpts

Verifier side

    $ ssh-keygen -t rsa
    $ ssh-copy-id foo@hostname

This example use collector and verifier on the same host.

    $ ssh-copy-id foo@localhost

### 2.6. Setup OpenPTS Verifier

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

/boot/config-3.2.0-38-generic

    <snip>
    CONFIG_TCG_TPM=y
    CONFIG_TCG_TIS=m
    CONFIG_TCG_NSC=m
    CONFIG_TCG_ATMEL=m
    CONFIG_TCG_INFINEON=m
    <snip>
    # CONFIG_IMA is not set
    <snip>

***
## 4. Errors


***
## 5. Misc.
