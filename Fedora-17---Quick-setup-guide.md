OpenPTS 0.2.6 on Fedora 17

Tested environment:
PC: Thinkpad T60p (2007-93J)
OS: Fedora 17 (i686)
Kernel: 3.6.2-4.fc17.i686

Install Fedora 17

$ yum install kernel-modules-extra

$ yum install openpts

/etc/tcsd.conf
firmware_log_file = /sys/kernel/security/tpm0/binary_bios_measurements
firmware_pcrs = 0,1,2,3,4,5,6,7


/boot/config-3.6.2-4.fc17.i686
---
<snip>
CONFIG_TCG_TPM=m
CONFIG_TCG_TIS=m
CONFIG_TCG_NSC=m
CONFIG_TCG_ATMEL=m
CONFIG_TCG_INFINEON=m
<snip>
# CONFIG_IMA is not set
<snip>
---

# pwd
/lib/modules/3.6.2-4.fc17.i686/kernel/drivers/char/tpm
tpm_bios.ko  tpm.ko

/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm/tpm_atmel.ko
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm/tpm_infineon.ko
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm/tpm_nsc.ko
/lib/modules/3.6.3-1.fc17.i686/extra/drivers/char/tpm/tpm_tis.ko


