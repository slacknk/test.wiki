## LUKSonLVM
* _slack15.0/[Installing Slackware on encrypted volumes](https://slackware.uk/slackware/slackware64-15.0/README_CRYPT.TXT)
* _slack15.0/[Installing Slackware on Logical volumes](https://slackware.uk/slackware/slackware64-15.0/README_LVM.TXT)

```
# dd if=/dev/zero of=/dev/mapper/sdc_luks bs=1M status=progress
# pvcreate /dev/mapper/sdc_luks -v
# pvdisplay /dev/mapper/sdc_luks
# pvs
# pvscan

```
