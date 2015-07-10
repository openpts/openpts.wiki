CAUTION) This document is still a work in progress.

# OpenPTS 0.2.6 on Ubuntu 14.04

## 1. Environment of this guide

Env 1)

    PC: Intel DQ77KB (w/ TPM 1.2)
    OS: Ubuntu 14.04 (amd64)
    Kernel: 3.16.0-41-generic
    TrouSerS: 0.3.11.2-1
    OpenSSL: 1.0.1f-1ubuntu2.15

## 2. Setup

Install Ubuntu 12.04 LTS

### 2.0. Install required packages

    $ sudo apt-get install automake autoconf libtool cvs fakeroot debhelper gettext trousers libtspi-dev tpm-tools libxml2 libxml2-dev libuuid1 uuid-dev autopoint uuid libossp-uuid16 git

#### ERROR
Setting up trousers (0.3.11.2-1) ...
 * Starting Trusted Computing daemon tcsd                                                                                                                                                                                      [fail] 
invoke-rc.d: initscript trousers, action "start" failed.
No apport report written because the error message indicates its a followup error from a previous failure.

https://bugs.launchpad.net/ubuntu/+source/trousers/+bug/963587
https://launchpadlibrarian.net/174841868/trousers_init_remove_chuid.patch

Apply the patch, then

    $ sudo apt-get install trousers tpm-tools
    $ tpm_version
      TPM 1.2 Version Info:
      Chip Version:        1.2.3.69
      Spec Level:          2
      Errata Revision:     3
      TPM Vendor ID:       WEC
      TPM Version:         01010000
      Manufacturer Info:   57454300


### 2.1. Build and install openpts

    $ git clone https://github.com/openpts/openpts.git
    $ cd openpts/
    $ sh ./bootstrap.sh
    $ ./configure
    $ make dpkg-buildpackage
    $ sudo dpkg -i ../openpts_0.2.6_amd64.deb


    $ sudo groupadd -r ptsc
    $ sudo usermod -a -G ptsc yourname

#### ERROR

    $ make dpkg-buildpackage
    <snip>
    ptsc.c:460:16: error: ignoring return value of ‘setegid’, declared with attribute warn_unused_result [-Werror=unused-result]
    ptsc.c:470:16: error: ignoring return value of ‘setegid’, declared with attribute warn_unused_result [-Werror=unused-result]





### 2.2. Setup TSS

OpenPTS access the BIOS eventlog through TSS. By default TSS is not configured to access the BIOS eventlog.

### 2.2.1. Configuration files

Edit /etc/tcsd.conf file to access the BIOS eventlog.

    firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
    firmware_pcrs = 0,1,2,3,4,5,6,7

Edit /etc/ptsc.conf 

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

    $ sudo service trousers restart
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

    $ tpm_takeownership -y -z
    $ tpm_getpubek -z

#### ERROR

    $ tpm_takeownership -y -z
    Tspi_TPM_TakeOwnership failed: 0x00000023 - layer=tpm, code=0023 (35), No EK

Create EK before take the TPM ownership.

    $ tpm_createek
    $ tpm_takeownership -y -z

### 2.4. Setup OpenPTS Collector

Initialize PTS collector

    $ sudo ptsc -i
    Sign key  location: SYSTEM
    Generate uuid: efe46bc2-2429-11e5-a882-4c72b9b15050 
    Generate UUID (for RM): f010b826-2429-11e5-a882-4c72b9b15050 
    level 0 Reference Manifest  : /var/lib/openpts//f010b826-2429-11e5-a882-4c72b9b15050/rm0.xml
   
    ptsc has successfully initialized!
    
    # ptsc -t
    selftest - OK


OK, your PTS collector is ready.

### 2.5. Setup SSH

Collector side (change "foo" to your account)

    $ sudo service sshd start
    $ sudo usermod -a -G ptsc foo
    $ sudo chgrp ptsc -R /var/lib/openpts

Verifier side (change "foo@hostname" to your account)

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

    $ openpts -VV localhost
    Config file         : /home/foo/.openpts/openpts.conf
    Verbosity           : 2
    Logging location    : /home/foo/.openpts/openpts.log
    Logging(debig) mode : 0x0
    Target: localhost
    Collector UUID: efe46bc2-2429-11e5-a882-4c72b9b15050 (date: 2015-07-06-21:57:04)
    Manifest UUID: f010b826-2429-11e5-a882-4c72b9b15050 (date: 2015-07-06-21:57:04)
    username(ssh): default
    port(ssh): default
    policy file: /home/foo/.openpts/efe46bc2-2429-11e5-a882-4c72b9b15050/policy.conf
    property file: /home/foo/.openpts/efe46bc2-2429-11e5-a882-4c72b9b15050/vr.properties
    integrity: valid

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


***
## 6. TrustedGrub2

### Build DPKG of TrustedGrub2

    $ sudo apt-get install build-essential devscripts
    $ sudo apt-get build-dep grub2
    $ git clone https://github.com/Sirrix-AG/TrustedGRUB2.git
    $ cd TrustedGRUB2
    $ wget http://archive.ubuntu.com/ubuntu/pool/main/g/grub2/grub2_2.02~beta2-9.debian.tar.xz
    $ tar xvfJ grub2_2.02~beta2-9.debian.tar.xz
    $ make distclean
    $ time dpkg-buildpackage -r -uc -b -j6


#### ERROR
fatal error: grub/machine/tpm.h: No such file or directory
include/grub/i386/pc/tpm.h


#### ERROR
cat syminfo.lst | sort | mawk -f ../../../grub-core/genmoddep.awk > moddep.lst || (rm -f moddep.lst; exit 1)
__adddf3 in 915resolution is not defined
__divdf3 in 915resolution is not defined
__fixdfsi in 915resolution is not defined
__floatsidf in 915resolution is not defined
__muldf3 in 915resolution is not defined
__subdf3 in 915resolution is not defined

http://savannah.gnu.org/bugs/?45310
http://blog.gmane.org/gmane.comp.boot-loaders.grub.bugs


### Build TrustedGrub2 (TEST)

    $ sudo apt-get install build-essential devscripts
    $ sudo apt-get build-dep grub2
    $ git clone https://github.com/Sirrix-AG/TrustedGRUB2.git
    $ cd TrustedGRUB2
    $ ./autogen.sh
    $ ./configure --prefix=/usr/local --enable-device-mapper
    $ make


#### Rebuild DPKG of Grub2 (TEST)

    http://packages.ubuntu.com/trusty/grub2

    $ sudo apt-get install build-essential devscripts
    $ sudo apt-get build-dep grub2
    $ dget -u http://archive.ubuntu.com/ubuntu/pool/main/g/grub2/grub2_2.02~beta2-9.dsc
    $ cd grub2_2.02~beta2-9
    $ time dpkg-buildpackage -r -uc -b
    real	31m24.844s
    user	24m56.629s
    sys		5m44.834s

    $ time dpkg-buildpackage -r -uc -b -j6
    real	12m54.195s
    user	29m42.596s
    sys	5m26.958s


#### Info of how to repair the grub2 if you have a trouble. 

http://howtoubuntu.org/how-to-repair-restore-reinstall-grub-2-with-a-ubuntu-live-cd
http://www.howtogeek.com/114884/how-to-repair-grub2-when-ubuntu-wont-boot/

***
## 6. tboot

get SINIT module
https://software.intel.com/en-us/articles/intel-trusted-execution-technology


    $ sudo apt-get install tboot
    $ sudo txt-stat