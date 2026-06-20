```
# dmesg -T | grep -i ata1
[Sat Jan 24 03:55:01 2026] ata1: SATA max UDMA/133 abar m2048@0xc0617000 port 0xc0617100 irq 24
[Sat Jan 24 03:55:01 2026] ata1: SATA link up 6.0 Gbps (SStatus 133 SControl 300)
[Sat Jan 24 03:55:01 2026] ata1.00: ATA-8: PLEXTOR PX-128M5Pro, 1.08, max UDMA/133
[Sat Jan 24 03:55:01 2026] ata1.00: 250069680 sectors, multi 1: LBA48 NCQ (depth 32), AA
[Sat Jan 24 03:55:01 2026] ata1.00: ATA Identify Device Log not supported
[Sat Jan 24 03:55:01 2026] ata1.00: ATA Identify Device Log not supported
[Sat Jan 24 03:55:01 2026] ata1.00: configured for UDMA/133
[Sat Jan 24 15:44:42 2026] ata1: SATA link up 6.0 Gbps (SStatus 133 SControl 300)
[Sat Jan 24 15:44:42 2026] ata1.00: ATA Identify Device Log not supported
[Sat Jan 24 15:44:42 2026] ata1.00: ATA Identify Device Log not supported
[Sat Jan 24 15:44:42 2026] ata1.00: configured for UDMA/133
```

```
# udisks --show-info /dev/${DISK} > /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.udisks-show-info
# lsscsi
# grep . /sys/class/block/${DISK}/device/model
# inxi -z -dxxx | grep -A1 /dev/${DISK}
  ID-1: /dev/sda vendor: Plextor model: PX-128M5Pro size: 119.24 GiB
    speed: 6.0 Gb/s type: SSD serial: <filter> rev: 1.08 scheme: MBR
```

## hdparm
> hdparm - get/set SATA/IDE device parameters
```
# hdparm -INTt /dev/${DISK} &> /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.hdparm-INTt
```
```
# hdparm -INTt /dev/${DISK} && hdparm -I /dev/${DISK} | grep 'Sector size:'
...
Checksum: correct
 max sectors   = 250069680/250069680, HPA is disabled
 Timing cached reads:   7226 MB in  1.99 seconds = 3622.69 MB/sec
 Timing buffered disk reads: 1404 MB in  3.00 seconds = 467.38 MB/sec
	Logical  Sector size:                   512 bytes
	Physical Sector size:                   512 bytes
```

## SMART Disks
> smartctl - Control and Monitor Utility for Self-Monitoring,  Analysis  and  Reporting Technology (SMART) Disks.
```
# smartctl -x /dev/$DISK > /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.smartctl-x
# smartctl -a /dev/$DISK > /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}.smartctl-a
# smartctl --health --attributes --log=error --log=selftest --log=selective /dev/$DISK
SMART overall-health self-assessment test result: PASSED

SMART Attributes Data Structure revision number: 1
Vendor Specific SMART Attributes with Thresholds:
ID# ATTRIBUTE_NAME          FLAG     VALUE WORST THRESH TYPE      UPDATED  WHEN_FAILED RAW_VALUE
  1 Raw_Read_Error_Rate     0x0003   100   100   070    Pre-fail  Always       -       0
  5 Reallocated_Sector_Ct   0x0003   100   100   000    Pre-fail  Always       -       0
  9 Power_On_Hours          0x0002   100   100   000    Old_age   Always       -       15123
 12 Power_Cycle_Count       0x0002   100   100   000    Old_age   Always       -       4273
177 Wear_Leveling_Count     0x0003   100   100   000    Pre-fail  Always       -       1273725
178 Used_Rsvd_Blk_Cnt_Chip  0x0003   100   100   000    Pre-fail  Always       -       0
181 Program_Fail_Cnt_Total  0x0003   100   100   000    Pre-fail  Always       -       0
182 Erase_Fail_Count_Total  0x0003   100   100   000    Pre-fail  Always       -       0
187 Reported_Uncorrect      0x0002   100   100   000    Old_age   Always       -       0
192 Power-Off_Retract_Count 0x0003   100   100   000    Pre-fail  Always       -       534
196 Reallocated_Event_Count 0x0003   100   100   000    Pre-fail  Always       -       0
198 Offline_Uncorrectable   0x0003   100   100   000    Pre-fail  Always       -       0
199 UDMA_CRC_Error_Count    0x0003   100   100   000    Pre-fail  Always       -       1
232 Available_Reservd_Space 0x0003   100   100   010    Pre-fail  Always       -       0
241 Host_Writes_32MiB       0x0003   100   100   000    Pre-fail  Always       -       1537382
242 Host_Reads_32MiB        0x0003   100   100   000    Pre-fail  Always       -       1765080

SMART Error Log Version: 1
No Errors Logged

SMART Self-test log structure revision number 1
Num  Test_Description    Status                  Remaining  LifeTime(hours)  LBA_of_first_error
# 1  Short offline       Completed without error       00%     34874         -
# 2  Short offline       Completed without error       00%     20026         -
# 3  Extended offline    Completed without error       00%     20026         -
# 4  Extended offline    Completed without error       00%     34100         -
# 5  Short offline       Completed without error       00%     34100         -
# 6  Extended offline    Completed without error       00%     38700         -
# 7  Short offline       Completed without error       00%     38700         -
# 8  Short offline       Completed without error       00%     38700         -
# 9  Short offline       Completed without error       00%     46601         -
#10  Short offline       Completed without error       00%     46601         -

Selective Self-tests/Logging not supported
```


## Current FS and Table
```
# blkid -s TYPE -s PTTYPE /dev/$DISK /dev/sda /dev/sdb
/dev/sdc: PTTYPE="gpt"
/dev/sda: PTTYPE="dos"
/dev/sdb: TYPE="crypto_LUKS"
```

```
# file -s /dev/$DISK
/dev/sdc: DOS/MBR boot sector; partition 1 : ID=0xee, start-CHS (0x0,0,2), end-CHS (0x3fc,211,46), startsector 1, 15633407 sectors
```

```
# fdisk -l /dev/$DISK
Disk /dev/sdc: 7.45 GiB, 8004304896 bytes, 15633408 sectors
Disk model: Cruzer Facet    
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: BB1A004F-7542-457C-8934-40BD58029021

Device      Start      End  Sectors  Size Type
/dev/sdc1    2048     4095     2048    1M BIOS boot
/dev/sdc2    4096   208895   204800  100M EFI System
/dev/sdc3  208896 15633374 15424479  7.4G Linux filesystem
```

```
# for i in \
'NAME,SIZE,PTTYPE,TYPE,MODEL,TRAN,VENDOR,STATE,REV,ALIGNMENT' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPENAME,PARTLABEL,PARTFLAGS' \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,LABEL,PARTTYPE' ; do lsblk -o $i /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------" ; done
NAME    SIZE PTTYPE TYPE MODEL        TRAN VENDOR   STATE    REV ALIGNMENT
sdc     7.5G gpt    disk Cruzer Facet usb  SanDisk  running 1.26         0
├─sdc1    1M gpt    part                                                 0
├─sdc2  100M gpt    part                                                 0
└─sdc3  7.4G gpt    part                                                 0
--------------------------------------------------------------------------------
NAME    SIZE PTTYPE TYPE FSTYPE FSVER LABEL    PARTTYPENAME     PARTLABEL            PARTFLAGS
sdc     7.5G gpt    disk                                                             
├─sdc1    1M gpt    part vfat   FAT12 DOS      BIOS boot        BIOS Boot Partition  
├─sdc2  100M gpt    part vfat   FAT32 ESP      EFI System       EFI System Partition 
└─sdc3  7.4G gpt    part ext4   1.0   LIVESLAK Linux filesystem Slackware Linux      0x4
--------------------------------------------------------------------------------
NAME    SIZE PTTYPE TYPE FSTYPE FSVER LABEL    PARTTYPE
sdc     7.5G gpt    disk                       
├─sdc1    1M gpt    part vfat   FAT12 DOS      21686148-6449-6e6f-744e-656564454649
├─sdc2  100M gpt    part vfat   FAT32 ESP      c12a7328-f81f-11d2-ba4b-00a0c93ec93b
└─sdc3  7.4G gpt    part ext4   1.0   LIVESLAK 0fc63daf-8483-4772-8e79-3d69d8477de4
--------------------------------------------------------------------------------
```

```
# parted /dev/${DISK} --script unit s --script print free
# for i in {compact,kb,kib,B,s} ; \
do parted /dev/${DISK} --script unit ${i} --script print free && echo -e "\
--------------------------------------------------------------------------------"; done \
&& for i in {min,opt} ;do echo -e "alignment_${i}" && for p in {1..9} ; \
do parted /dev/${DISK} align-check ${i} ${p} ;done ; echo -e "\
--------------------------------------------------------------------------------"; done
Model: SanDisk Cruzer Facet (scsi)
Disk /dev/sdc: 8004MB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start   End     Size    File system  Name                  Flags
        17.4kB  1049kB  1031kB  Free Space
 1      1049kB  2097kB  1049kB               BIOS Boot Partition   bios_grub
 2      2097kB  107MB   105MB   fat32        EFI System Partition  boot, esp
 3      107MB   8004MB  7897MB  ext4         Slackware Linux       legacy_boot

--------------------------------------------------------------------------------
Model: SanDisk Cruzer Facet (scsi)
Disk /dev/sdc: 8004305kB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start     End        Size       File system  Name                  Flags
        17.4kB    1049kB     1031kB     Free Space
 1      1049kB    2097kB     1049kB                  BIOS Boot Partition   bios_grub
 2      2097kB    106955kB   104858kB   fat32        EFI System Partition  boot, esp
 3      106955kB  8004288kB  7897333kB  ext4         Slackware Linux       legacy_boot

--------------------------------------------------------------------------------
Model: SanDisk Cruzer Facet (scsi)
Disk /dev/sdc: 7816704kiB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start      End         Size        File system  Name                  Flags
        17.0kiB    1024kiB     1007kiB     Free Space
 1      1024kiB    2048kiB     1024kiB                  BIOS Boot Partition   bios_grub
 2      2048kiB    104448kiB   102400kiB   fat32        EFI System Partition  boot, esp
 3      104448kiB  7816687kiB  7712240kiB  ext4         Slackware Linux       legacy_boot

--------------------------------------------------------------------------------
Model: SanDisk Cruzer Facet (scsi)
Disk /dev/sdc: 8004304896B
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start       End          Size         File system  Name                  Flags
        17408B      1048575B     1031168B     Free Space
 1      1048576B    2097151B     1048576B                  BIOS Boot Partition   bios_grub
 2      2097152B    106954751B   104857600B   fat32        EFI System Partition  boot, esp
 3      106954752B  8004287999B  7897333248B  ext4         Slackware Linux       legacy_boot

--------------------------------------------------------------------------------
Model: SanDisk Cruzer Facet (scsi)
Disk /dev/sdc: 15633408s
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags: 

Number  Start    End        Size       File system  Name                  Flags
        34s      2047s      2014s      Free Space
 1      2048s    4095s      2048s                   BIOS Boot Partition   bios_grub
 2      4096s    208895s    204800s    fat32        EFI System Partition  boot, esp
 3      208896s  15633374s  15424479s  ext4         Slackware Linux       legacy_boot

--------------------------------------------------------------------------------
alignment_min
1 aligned
2 aligned
3 aligned
Error: Partition doesn't exist.
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
--------------------------------------------------------------------------------
alignment_opt
1 aligned
2 aligned
3 aligned
Error: Partition doesn't exist.
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
Error: Partition doesn't exist.                                           
--------------------------------------------------------------------------------
```

```
# for s in {first-in-largest,first-aligned-in-largest,end-of-largest,display-alignment,print,verify}; do \
echo -e "> sgdisk --${s} /dev/${DISK}" && sgdisk --${s} /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------"; done
> sgdisk --first-in-largest /dev/sdc
34
--------------------------------------------------------------------------------
> sgdisk --first-aligned-in-largest /dev/sdc
34
--------------------------------------------------------------------------------
> sgdisk --end-of-largest /dev/sdc
2047
--------------------------------------------------------------------------------
> sgdisk --display-alignment /dev/sdc
2048
--------------------------------------------------------------------------------
> sgdisk --print /dev/sdc
Disk /dev/sdc: 15633408 sectors, 7.5 GiB
Model: Cruzer Facet    
Sector size (logical/physical): 512/512 bytes
Disk identifier (GUID): BB1A004F-7542-457C-8934-40BD58029021
Partition table holds up to 128 entries
Main partition table begins at sector 2 and ends at sector 33
First usable sector is 34, last usable sector is 15633374
Partitions will be aligned on 2048-sector boundaries
Total free space is 2014 sectors (1007.0 KiB)

Number  Start (sector)    End (sector)  Size       Code  Name
   1            2048            4095   1024.0 KiB  EF02  BIOS Boot Partition
   2            4096          208895   100.0 MiB   EF00  EFI System Partition
   3          208896        15633374   7.4 GiB     8300  Slackware Linux
--------------------------------------------------------------------------------
> sgdisk --verify /dev/sdc

Caution: Partition 3 doesn't end on a 2048-sector boundary. This may
result in problems with some disk encryption tools.

No problems found. 2014 free sectors (1007.0 KiB) available in 1
segments, the largest of which is 2014 (1007.0 KiB) in size.
--------------------------------------------------------------------------------
```

## LUKS2
```
# cryptsetup -v --type luks2 --allow-discards luksOpen /dev/${DISK} luks2_${DISK}
```
```
# cryptsetup -v --type luks2 luksDump /dev/${DISK} &> /tmp/$( date +'%Y%m%d__%H%M%S' ).luksDump_${DISK}
# cryptsetup -v status /dev/mapper/luks2_${DISK}
/dev/mapper/luks2_sda7 is active and is in use.
  type:    LUKS2
  cipher:  aes-xts-plain64
  keysize: 512 bits
  key location: keyring
  device:  /dev/sda7
  sector size:  512
  offset:  32768 sectors
  size:    20938752 sectors
  mode:    read/write
  flags:   discards 
Command successful.
```
```
# umount luks2_${DISK}
# cryptsetup -v --type luks2 luksClose luks2_${DISK}
```

## MDADM
```
# umount /dev/${DISK}
# mdadm --stop /dev/${DISK}
# mdadm --assemble --scan
```

```
# mdadm --verbose --query /dev/${DISK}
# cat /proc/mdstat
```

```
# mdadm --detail --scan /dev/${DISK}
# mdadm --detail --scan
# mdadm --verbose --examine --scan
```

```
# mdadm --verbose --detail /dev/${DISK}
# mdadm --verbose --examine /dev/dm-1
# mdadm --verbose --examine /dev/dm-2
```

## USB-flash
```
# inxi -Dxxx -z
# lsblk -o 'NAME,SIZE,PTTYPE,TYPE,FSTYPE,MODEL,TRAN,VENDOR,STATE,REV,ALIGNMENT' /dev/${DISK}
# hdparm -t /dev/${DISK}
# lsblk -o \
'NAME,SIZE,PTTYPE,TYPE,FSTYPE,FSVER,PARTTYPE,PARTTYPENAME,PARTLABEL,LABEL,ALIGNMENT,MODEL,TRAN,VENDOR,STATE,REV' \
/dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------"
```

```
# mkdrip -p /tmp/${DISK}1
# mount /dev/${DISK}1 /tmp/${DISK}1
# cd /tmp/${DISK}1
```
```
[10Tb] # hdparm -t /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------" && \
for i in {1,4,10} ; do \
sync && sleep 20s && dd if=/dev/zero of=tempfile bs=${i}M count=1000 oflag=direct ; \
sync && sleep 20s && dd if=tempfile of=/dev/null bs=${i}M count=1000 iflag=direct ; \
sync && sleep 10s && rm -v tempfile && echo -e "\
-------------------------------------------------------- [ $( date +%H:%M:%S ) ]" ; done
```
```
# hdparm -t /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------" \
&& for i in {1,10,100,200,500,1000,1024 } ; do \
sync && sleep 20s && \
sync && sleep 20s && dd if=/dev/zero of=tempfile bs=${i}M count=1000 oflag=direct ; \
sync && sleep 20s && dd if=tempfile of=/dev/null bs=${i}M count=1000 iflag=direct ; \
sync && sleep 10s && rm -v tempfile && echo -e "\
-------------------------------------------------------- [ $( date +%H:%M:%S ) ]" ; done
```

## Links
* [SATA-to-MOLEX Adapter: Safety, Fire Risk & 4.5A Limit Guide](https://www.faceofit.com/sata-to-molex-adapter/)
* [Как узнать информацию о жестких дисках (серийный номер, модель, интерфейс)](https://linux-notes.org/kak-uznat-informatsiyu-o-zhestkih-diskah-serijny-j-nomer-model-interfejs/)

## Notes
[FAQ : Винчестеры (HDD) : S.M.A.R.T. (SMART) : Описание SMART](https://www.bestor.spb.ru/v3/faq?cat_id=1037&subcat_id=1114&faq_id=1115)
```
>  01 01 Raw Read Error Rate	      частота ошибок при чтении данных с диска
>  03 03 Spin-Up Time                 время раскрутки пакета дисков из состояния покоя до рабочей скорости
>  05 05 Reallocated Sectors Count    число операций переназначения секторов
>  07 07 Seek Error Rate	      частота ошибок при позиционировании блока головок
>  10 0A Spin-Up Retry Count	      число повторных попыток раскрутки дисков до рабочей скорости, в случае если первая попытка была неудачной.
> 196 C4 Reallocation Event Count     Число операций переназначения
> 197 C5 Current Pending Sector Count В поле хранится число секторов, являющихся кандидатами на замену
> 198 C6 Uncorrectable Sector Count   число неисправимых ошибок при обращении к сектору
> 220 DC Disk Shift	              Дистанция смещения блока дисков относительно шпинделя
```

***
