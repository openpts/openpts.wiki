# OpenPTS 0.2.6 on Fedora 17

## Tested environment
PC: Thinkpad T60p (2007-93J)
OS: Fedora 17 (i686)
Kernel: 3.6.2-4.fc17.i686
TrouSerS: trousers-0.3.9-1.fc17.i686

## Setup

Install Fedora 17

### Install packages

    # yum install kernel-modules-extra
    # yum install tpm-tools
    # yum install openpts

### Configuration files

SELinux policy is inadequate.
Edit /etc/selinux/config file to set permissive mode.

    SELINUX=permissive

After the change, you need reboot system to disable the SELinux enforcement.

Edit /etc/tcsd.conf file to access the BIOS eventlog.

    firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
    firmware_pcrs = 0,1,2,3,4,5,6,7

###  Setup TSS

    $ sudo modprobe tpm_tis
    $ sudo service tcsd start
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

### Take TPM ownership

    # tpm_takeownership -y -z


### Setup 


## Files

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

## Errors
### Can not access IML

    Oct 29 13:05:46 t60p tcsd[2479]: Starting tcsd: [  OK  ]
    Oct 29 13:05:51 t60p TCSD TCS[2484]: TrouSerS ERROR: Error opening BIOS Eventlog file /sys/kernel/security/tpm0/binary_bios_measurements: Permission denied

=> Disable SELinux

### Can not take TPM ownweship

    # tpm_takeownership -y -z
    Tspi_TPM_TakeOwnership failed: 0x00002004 - layer=tcs, code=0004 (4), Internal software error

    # cat /sys/class/misc/tpm0/device/owned
    0

## Misc.
### Build trousers

    $ yumdownloader --source trousers







