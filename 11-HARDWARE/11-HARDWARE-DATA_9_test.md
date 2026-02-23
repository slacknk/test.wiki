## S.M.A.R.T.
> Self-Monitoring,  Analysis  and  Reporting Technology (SMART)
```
Model Family:     Seagate Laptop HDD
Device Model:     ST320LT012
User Capacity:    320,072,933,376 bytes [320 GB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Form Factor:      2.5 inches
SATA Version is:  SATA 2.6, 3.0 Gb/s (current: 3.0 Gb/s)

Short self-test routine recommended polling time:      (   1) minutes.
Extended self-test routine recommended polling time:   (  81) minutes.
Conveyance self-test routine recommended polling time: (   2) minutes.

# smartctl --capabilities /dev/${DISK}
# smartctl --log=error /dev/${DISK}
# smartctl --log=selftest /dev/${DISK}
# smartctl --log=selective /dev/${DISK}
```
```
# smartctl --test=conveyance /dev/${DISK}
# smartctl --test=short /dev/${DISK}
# smartctl --test=long /dev/${DISK}
# smartctl --test=select,0-max /dev/${DISK}
```

## BADBLOCKS
> badblocks - search a device for bad blocks
```
# badblocks -svw -t random -o /tmp/$( date +'%Y%m%d__%H%M%S' )_${DISK}_badblocks.svw-t_random /dev/${DISK}
```
```
# badblocks -vs /dev/${DISK}
# badblocks -vsn /dev/${DISK} # non-destructive read-write mode
# badblocks -vsw -t random /dev/${DISK}
# badblocks -vsw /dev/${DISK} # write-mode test
```

### [Badblocks-Alternatives](https://wiki.archlinux.org/title/Badblocks#Alternatives)
> Since badblocks was originally written to verify floppy disks, its design isn’t construed for modern HDDs. 
> With sizes such as 18 TB drives, even the regular tip to use -b 4096 won’t help anymore. 
> https://www.reddit.com/r/DataHoarder/comments/fbst8m/alternative_to_badblocks/
```
# cryptsetup open /dev/${DISK} ${DISK}_plain --type plain --cipher aes-xts-plain64
# shred -v -n 0 -z /dev/mapper/${DISK}_plain
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...279MiB/299GiB 0%
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...298GiB/299GiB 99%
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...299GiB/299GiB 100%
```
```
# cmp -b /dev/zero /dev/mapper/${DISK}_plain 
cmp: EOF on /dev/mapper/sdc_plain after byte 320072933376, in line 1
```
```
# cryptsetup -v luksClose ${DISK}_plain 
Command successful.
```

## FS
```
# fsck -vcck /dev/${DISK}1
# mkfs.ext2 -cc /dev/${DISK}
```

## Links
* https://wiki.archlinux.org/title/Badblocks
* https://wiki.archlinux.org/title/S.M.A.R.T.
* https://wiki.bitplan.com/index.php/Bad_Block_Howto
***
