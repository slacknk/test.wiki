Before, see 'DATA_INFO' and '_CLEAN.md' for clean/erase data
***

```
# LANG=en_US.UTF-8 ; DISK=sdb ; fdisk -l /dev/${DISK} && smartctl --attributes --log=error /dev/${DISK}
```

<!-- ####################################################################### -->
# FDE
> Full Disk Encryption

## FDE -> LUKS2
```
# dd bs=4M status=progress conv=fsync if=/dev/zero of=/dev/${DISK}
# cryptsetup -v --type luks2 luksFormat /dev/${DISK}
# cryptsetup -v --type luks2 luksChangeKey /dev/${DISK}
# cryptsetup -v --type luks2 --allow-discards luksOpen /dev/${DISK} luks2_${DISK}
# cryptsetup -v --type luks2 luksDump /dev/${DISK} &> /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.luksDump
# cryptsetup -v status /dev/mapper/luks2_${DISK} &> /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.luksStatus
```

##### FDE -> LUKS2 -> Xfs
```
# dd bs=1M status=progress conv=fsync if=/dev/zero of=/dev/mapper/luks2_${DISK}
# mkfs.xfs /dev/mapper/luks2_${DISK}
```
```
# mkdir -pv /tmp/luks2_${DISK}-xfs
# mount --types xfs --options noatime,discard /dev/mapper/luks2_${DISK} /tmp/luks2_${DISK}-xfs
# cd /tmp/luks2_${DISK}-xfs
```
```
# for i in \
'NAME,SIZE,PTTYPE,TYPE,MODEL,TRAN,VENDOR,STATE,REV,ALIGNMENT' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPENAME,PARTLABEL,PARTFLAGS' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPE' ; do lsblk -o $i /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------" ; done
NAME          SIZE PTTYPE TYPE  MODEL             TRAN VENDOR   STATE    REV ALIGNMENT
sdd         298.1G        disk  ST320LT012-9WS14C usb  ST320LT0 running 0            0
└─luks2_sdd 298.1G        crypt                                 running              0
--------------------------------------------------------------------------------
NAME          SIZE PTTYPE TYPE  FSTYPE      FSVER LABEL PARTTYPENAME PARTLABEL PARTFLAGS
sdd         298.1G        disk  crypto_LUKS 2                                  
└─luks2_sdd 298.1G        crypt xfs                                            
--------------------------------------------------------------------------------
NAME          SIZE PTTYPE TYPE  FSTYPE      FSVER LABEL PARTTYPE
sdd         298.1G        disk  crypto_LUKS 2           
└─luks2_sdd 298.1G        crypt xfs                     
--------------------------------------------------------------------------------
```
```
# cd -
# umount /tmp/luks2_${DISK}-xfs
# cryptsetup -v --type luks2 luksClose luks2_${DISK}
# udisks --detach /dev/${DISK}
```

<!-- ####################################################################### -->
# GPT
> ```
> gptfdisk: gptfdisk (GPT fdisk utilities)
> gptfdisk:
> gptfdisk: GPT fdisk (consisting of the gdisk, cgdisk, sgdisk, and fixparts
> gptfdisk: programs) is a set of text-mode partitioning tools for using a GPT
> gptfdisk: (GUID Partition Table), rather than the traditional MBR (Master Boot
> gptfdisk: Record) partition tables. It features several partitioning tools,
> gptfdisk: recovery tools to help you deal with corrupt partition tables, and the
> gptfdisk: ability to convert MBR disks to GPT format.
> gptfdisk:
> gptfdisk: Homepage: http://sourceforge.net/projects/gptfdisk/
> ```
```
# for i in {9..1} ; do wipefs --offset 0x1fe /dev/${DISK}${i} ; done
# for i in {9..1} ; do wipefs --all /dev/${DISK}${i} ; done
# wipefs --force --offset 0x1fe /dev/${DISK}
# wipefs --force --all /dev/${DISK}
# dd status=progress conv=fsync count=1 if=/dev/zero of=/dev/${DISK}
# dd status=progress conv=fsync bs=4M if=/dev/zero of=/dev/${DISK}
# smartctl --attributes --log=error /dev/${DISK}
```
```
# blkdiscard --verbose --force --secure /dev/${DISK} && smartctl --attributes --log=error /dev/${DISK}
# blkdiscard --verbose --force /dev/${DISK} && smartctl --attributes --log=error /dev/${DISK}
```

<!-- ####################################################################### -->
## GPT -> LUKS2 
```
# sgdisk --zap --zap-all --clear --align-end --new 1 --typecode 1:8300 --verify /dev/${DISK}
# cryptsetup -v --type luks2 luksFormat /dev/${DISK}1
# cryptsetup -v --type luks2 luksChangeKey /dev/${DISK}1
# cryptsetup -v --type luks2 --allow-discards luksOpen /dev/${DISK}1 luks2_${DISK}1
# dd bs=1M status=progress conv=fsync if=/dev/zero of=/dev/mapper/luks2_${DISK}1
# smartctl --attributes /dev/${DISK}
```

### GPT -> LUKS2 -> Xfs
```
--------------------------------------------------------------------------------" ; done
NAME             SIZE PTTYPE TYPE  MODEL             TRAN VENDOR   STATE    REV ALIGNMENT
sdc            298.1G gpt    disk  ST320LT012-9WS14C usb  ST320LT0 running 0            0
└─sdc1         298.1G gpt    part                                                       0
  └─luks2_sdc1 298.1G        crypt                                 running              0
--------------------------------------------------------------------------------
NAME             SIZE PTTYPE TYPE  FSTYPE      FSVER LABEL PARTTYPENAME     PARTLABEL PARTFLAGS
sdc            298.1G gpt    disk                                                     
└─sdc1         298.1G gpt    part  crypto_LUKS 2           Linux filesystem           
  └─luks2_sdc1 298.1G        crypt xfs                                                
--------------------------------------------------------------------------------
NAME             SIZE PTTYPE TYPE  FSTYPE      FSVER LABEL PARTTYPE
sdc            298.1G gpt    disk                          
└─sdc1         298.1G gpt    part  crypto_LUKS 2           0fc63daf-8483-4772-8e79-3d69d8477de4
  └─luks2_sdc1 298.1G        crypt xfs                     
--------------------------------------------------------------------------------
```
```
# mkfs.xfs /dev/mapper/luks2_${DISK}1
# mkdir -pv /tmp/luks2_${DISK}1
# mount --types xfs --options noatime,discard /dev/mapper/luks2_${DISK}1 /tmp/luks2_${DISK}1
# cd /tmp/luks2_${DISK}1
```
```
LOG="/tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}"
```
```
# for i in {1,10,100} ; \
do dd if=/dev/zero of=tempfile bs=${i}M count=1024 oflag=direct && sleep 10s \
&& dd if=tempfile of=/dev/null bs=${i}M count=1024 iflag=direct && sleep 10s \
&& rm -v tempfile && sleep 10s && echo -e "\
--------------------------------------------------------------------------------" ; done &> ${LOG}1.dd
# for i in \
'NAME,SIZE,PTTYPE,TYPE,MODEL,TRAN,VENDOR,STATE,REV,ALIGNMENT' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPENAME,PARTLABEL,PARTFLAGS' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPE' ; do lsblk -o $i /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------" ; done &> ${LOG}.lsblk
# smartctl -x /dev/$DISK &> ${LOG}.smartctl-x
# hdparm -INTt /dev/${DISK} &> ${LOG}.hdparm-INTt
# udisks --show-info /dev/${DISK} > ${LOG}.udisks--show-info
# cryptsetup -v --type luks2 luksDump /dev/${DISK}1 &> ${LOG}1.cryptsetup_luksDump
# cryptsetup -v status /dev/mapper/luks2_${DISK}1 &> ${LOG}1.cryptsetup_status
```
```
# smartctl --attributes --log=error /dev/${DISK}
# cd /tmp && umount /tmp/luks2_${DISK}1
# cryptsetup -v --type luks2 luksClose luks2_${DISK}1 && udisks --detach /dev/${DISK}
```


<!-- ####################################################################### -->
# Notes
[Format Linux LUKS partition](https://www.cyberciti.biz/security/howto-linux-hard-disk-encryption-with-luks-cryptsetup-command/)
> First, you need to write zeros to /dev/mapper/backup2 encrypted device. This will allocate block data with zeros. This ensures that outside world will see this as random data i.e. it protect against disclosure of usage patterns. Run the following dd command:
> ``` 
> dd if=/dev/zero of=/dev/mapper/backup2
> ```

[ON DIFFERENT CRYPTTAB FORMATS](https://manpages.debian.org/bookworm/cryptsetup/crypttab.5.en.html)
> Please note that there are several independent cryptsetup wrappers with their own crypttab format. This manpage covers Debian's implementation for initramfs scripts and SysVinit init scripts. systemd brings its own crypttab implementation. We try to cover the differences between the systemd and our implementation in this manpage, but if in doubt, better check the systemd crypttab(5) manpage, e.g. online at https://www.freedesktop.org/software/systemd/man/crypttab.html.

##### sgdisk.keys
```
--new 1 --typecode 1:0700 --change-name 1:"Microsoft basic data"
< 0FC63DAF-8483-4772-8E79-3D69D8477DE4 > --new 1 --typecode 1:8300 --change-name 1:"Linux filesystem"
< CA7D7CCB-63ED-4C53-861C-1742536059CC > --new 1 --typecode 1:8309 --change-name 1:"Linux LUKS"
< E6D6D379-F507-44C2-A23C-238F2A3DF928 > --new 1 --typecode 1:8e00 --change-name 1:"Linux LVM"
< A19D880F-05FC-4D3B-A006-743F0F84911E > --new 1 --typecode 1:fd00 --change-name 1:"Linux RAID"
```

<!-- ####################################################################### -->
# Links
* https://wiki.archlinux.org/title/GPT_fdisk
* https://wiki.archlinux.org/title/Parted
* https://wiki.archlinux.org/title/Advanced_Format#Partition_alignment
* https://wiki.archlinux.org/title/Dm-crypt/Drive_preparation#Wipe_LUKS_header
* https://www.rodsbooks.com/gdisk/sgdisk-walkthrough.html


<!-- ####################################################################### -->
# Logs

<!-- ####################################################################### -->
```
# hdparm -I /dev/${DISK}
# smartctl -x /dev/${DISK}
# hdparm -t /dev/${DISK} && sleep 30s && echo -e "\
--------------------------------------------------------------------------------" &&
for i in {1,5,10} ; \
do dd if=/dev/zero of=tempfile bs=${i}M count=1024 oflag=direct && sleep 30s \
&& dd if=tempfile of=/dev/null bs=${i}M count=1024 iflag=direct && sleep 30s \
&& rm -v tempfile && sleep 1m && echo -e "\
--------------------------------------------------------------------------------" ; done
```

<!-- ####################################################################### -->
```
[ 5210-ION ]-< QLC-fde_luks2_xfs >-( SATA-2 )-< x86_64 | i3-3217U @ 1.8GHz >
[ Micron_5210_MTFDDAK3T8QDE ]-< SATA Version is: SATA 3.2, 6.0 Gb/s (current: 3.0 Gb/s) >
{ Transport: Serial, ATA8-AST, SATA 1.0a, SATA II Extensions, SATA Rev 2.5, SATA Rev 2.6, SATA Rev 3.0 }
--------------------------------------------------------------------------------
 Timing buffered disk reads: 810 MB in  3.00 seconds = 269.78 MB/sec
--------------------------------------------------------------------------------
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 16.5367 s, 64.9 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 38.6102 s, 27.8 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 70.3911 s, 153 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 275.936 s, 38.9 MB/s
--------------------------------------------------------------------------------
21474836480 bytes (21 GB, 20 GiB) copied, 127.398 s, 169 MB/s
21474836480 bytes (21 GB, 20 GiB) copied, 537.95 s, 39.9 MB/s
--------------------------------------------------------------------------------

[ 860-EVO ]-< TLC-gpt_luks2_xfs >-( SATA-2 )-< x86_64 | i3-3217U @ 1.8GHz >
[ Samsung SSD 860 EVO 4TB ]-< SATA Version is: SATA 3.2, 6.0 Gb/s (current: 3.0 Gb/s) >
{ Transport: Serial, ATA8-AST, SATA 1.0a, SATA II Extensions, SATA Rev 2.5, SATA Rev 2.6, SATA Rev 3.0 }
--------------------------------------------------------------------------------
 Timing buffered disk reads: 820 MB in  3.00 seconds = 273.00 MB/sec
--------------------------------------------------------------------------------
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 21.759 s, 49.3 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 20.7604 s, 51.7 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 75.1087 s, 143 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 195.131 s, 55.0 MB/s
--------------------------------------------------------------------------------
21474836480 bytes (21 GB, 20 GiB) copied, 138.058 s, 156 MB/s
21474836480 bytes (21 GB, 20 GiB) copied, 325.366 s, 66.0 MB/s
--------------------------------------------------------------------------------
```

<!-- ####################################################################### -->
```
[ 860EVO ]-< gpt_luks2_xfs >-( sata-usb3 )-{ aarch64 | Cortex-A72 @ 2.0GHz }
--------------------------------------------------------------------------------
1073741824 bytes (1,1 GB, 1,0 GiB) copied, 16,0075 s, 67,1 MB/s
1073741824 bytes (1,1 GB, 1,0 GiB) copied, 15,5378 s, 69,1 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 56,7392 s, 189 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 126,733 s, 84,7 MB/s
--------------------------------------------------------------------------------
107374182400 bytes (107 GB, 100 GiB) copied, 426,625 s, 252 MB/s
107374182400 bytes (107 GB, 100 GiB) copied, 1278,24 s, 84,0 MB/s
--------------------------------------------------------------------------------
```
```
[ 860EVO ]-< gpt_luks2_xfs >-( sata-usb3 )-{ x86_64 | i3-3217U @ 1.8GHz }
--------------------------------------------------------------------------------
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 17.6182 s, 60.9 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 22.1553 s, 48.5 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 95.4595 s, 112 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 143.098 s, 75.0 MB/s
--------------------------------------------------------------------------------
107374182400 bytes (107 GB, 100 GiB) copied, 857.309 s, 125 MB/s
107374182400 bytes (107 GB, 100 GiB) copied, 720.046 s, 149 MB/s
--------------------------------------------------------------------------------
```
```
[ 860EVO ]-< gpt_luks2_xfs >-( sata-usb3 )-{ x86_64 | R5-PRO-5655GE @ 3.4GHz }
--------------------------------------------------------------------------------
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 3.43698 s, 312 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 2.87443 s, 374 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 30.7861 s, 349 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 25.8516 s, 415 MB/s
--------------------------------------------------------------------------------
107374182400 bytes (107 GB, 100 GiB) copied, 303.201 s, 354 MB/s
107374182400 bytes (107 GB, 100 GiB) copied, 255.913 s, 420 MB/s
--------------------------------------------------------------------------------
```
```
[ 860EVO ]-< gpt_luks2_xfs >-( sata-sata )-{ x86_64 | R5-PRO-5655GE @ 3.4GHz }
--------------------------------------------------------------------------------
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 3.43613 s, 312 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 3.20402 s, 335 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 22.536 s, 476 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 30.103 s, 357 MB/s
--------------------------------------------------------------------------------
107374182400 bytes (107 GB, 100 GiB) copied, 211.055 s, 509 MB/s
107374182400 bytes (107 GB, 100 GiB) copied, 206.743 s, 519 MB/s
--------------------------------------------------------------------------------
```

<!-- ####################################################################### -->
```
hdd-sata2-usb3_fde_luks2_xfs # for i in {1,10,100} ; \
do dd if=/dev/zero of=tempfile bs=${i}M count=1024 oflag=direct && sleep 10s \
&& dd if=tempfile of=/dev/null bs=${i}M count=1024 iflag=direct && sleep 10s \
&& rm -v tempfile && sleep 10s && echo -e "\
--------------------------------------------------------------------------------" ; done
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 18.1016 s, 59.3 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 18.9105 s, 56.8 MB/s
--------------------------------------------------------------------------------
10737418240 bytes (11 GB, 10 GiB) copied, 162.593 s, 66.0 MB/s
10737418240 bytes (11 GB, 10 GiB) copied, 143.071 s, 75.0 MB/s
--------------------------------------------------------------------------------
107374182400 bytes (107 GB, 100 GiB) copied, 1394.5 s, 77.0 MB/s
107374182400 bytes (107 GB, 100 GiB) copied, 1270.53 s, 84.5 MB/s
--------------------------------------------------------------------------------
```
```
hdd-sata2-usb3_fde_luks2_xfs # for i in {0,00,000} ; \
do dd if=/dev/zero of=tempfile bs=1M count=100${i} oflag=direct && sleep 10s \
&& dd if=tempfile of=/dev/null bs=1M count=100${i} iflag=direct && sleep 10s \
&& rm -v tempfile && sleep 10s && echo -e "\
--------------------------------------------------------------------------------" ; done
1048576000 bytes (1.0 GB, 1000 MiB) copied, 17.0158 s, 61.6 MB/s
1048576000 bytes (1.0 GB, 1000 MiB) copied, 17.3902 s, 60.3 MB/s
--------------------------------------------------------------------------------
10485760000 bytes (10 GB, 9.8 GiB) copied, 186.306 s, 56.3 MB/s
10485760000 bytes (10 GB, 9.8 GiB) copied, 182.576 s, 57.4 MB/s
--------------------------------------------------------------------------------
104857600000 bytes (105 GB, 98 GiB) copied, 1938.5 s, 54.1 MB/s
104857600000 bytes (105 GB, 98 GiB) copied, 1869.04 s, 56.1 MB/s
--------------------------------------------------------------------------------
```
