<!-- ####################################################################### -->
<!-- ####################################################################### -->
## LVM
```
# vgscan 
  Found volume group "HDD_luks2_lvm2" using metadata type lvm2

# wipefs --offset 0x1fe /dev/HDD_luks2_lvm2/lv*
wipefs: /dev/HDD_luks2_lvm2/lv1: offset 0x1fe not found
wipefs: /dev/HDD_luks2_lvm2/lv2: offset 0x1fe not found

# wipefs --all --force /dev/HDD_luks2_lvm2/lv*
/dev/HDD_luks2_lvm2/lv1: 4 bytes were erased at offset 0x00000000 (xfs): 58 46 53 42
/dev/HDD_luks2_lvm2/lv2: 4 bytes were erased at offset 0x00000000 (xfs): 58 46 53 42
```
```
# vgchange -an
  0 logical volume(s) in volume group "HDD_luks2_lvm2" now active

# lvremove -v HDD_luks2_lvm2
Do you really want to remove and DISCARD logical volume HDD_luks2_lvm2/lv1? [y/n]: y
  Accepted input: [y]
  Archiving volume group "HDD_luks2_lvm2" metadata (seqno 3).
  Releasing logical volume "lv1"
  Creating volume group backup "/etc/lvm/backup/HDD_luks2_lvm2" (seqno 4).
  Logical volume "lv1" successfully removed
Do you really want to remove and DISCARD logical volume HDD_luks2_lvm2/lv2? [y/n]: y
  Accepted input: [y]
  Releasing logical volume "lv2"
  Creating volume group backup "/etc/lvm/backup/HDD_luks2_lvm2" (seqno 5).
  Logical volume "lv2" successfully removed

# vgremove -v HDD_luks2_lvm2
  Archiving volume group "HDD_luks2_lvm2" metadata (seqno 5).
  Removing physical volume "/dev/mapper/luks2_sda" from volume group "HDD_luks2_lvm2"
  Volume group "HDD_luks2_lvm2" successfully removed

# pvremove -v /dev/mapper/luks2_sda 
  Labels on physical volume "/dev/mapper/luks2_sda" successfully wiped.

# wipefs --offset 0x1fe /dev/mapper/luks2_sda 
# wipefs --all --force /dev/mapper/luks2_sda
```

<!-- ####################################################################### -->
<!-- ####################################################################### -->
## MDADM
```
# for i in {9..1} ; do mdadm --zero-superblock --force /dev/${DISK}${i} ; done
# for i in {9..1} ; do wipefs --force --offset 0x1fe /dev/${DISK}${i} ; done
# for i in {9..1} ; do wipefs --force --all /dev/${DISK}${i} ; done
```
```
# mdadm --zero-superblock --force /dev/${DISK}
# wipefs --force --offset 0x1fe /dev/${DISK}
# wipefs --force --all /dev/${DISK}
```

<!-- ####################################################################### -->
<!-- ####################################################################### -->
## LUKS2
```
# cryptsetup -v --type luks2 --allow-discards luksOpen /dev/${DISK}1 luks2_${DISK}1

# wipefs --force --offset 0x1fe /dev/mapper/luks2_${DISK}1
# wipefs --force --all /dev/mapper/luks2_${DISK}1

# dd count=1 status=progress if=/dev/zero of=/dev/mapper/luks2_${DISK}1
# dd bs=4M status=progress conv=fsync if=/dev/random of=/dev/mapper/luks2_${DISK}1
# dd bs=4M status=progress conv=fsync if=/dev/zero of=/dev/mapper/luks2_${DISK}1

# shred --verbose --iterations=1 --random-source=/dev/random --zero /dev/mapper/luks2_${DISK}1
```
```
# cryptsetup -v --type luks2 luksClose luks2_${DISK}1

# cryptsetup -v luksKillSlot /dev/${DISK}1 1
# cryptsetup -v luksKillSlot /dev/${DISK}1 0

# cryptsetup -v luksRemoveKey /dev/${DISK}1
# cryptsetup -v luksErase /dev/${DISK}1
```

<!-- ####################################################################### -->
<!-- ####################################################################### -->
## Disk
```
# for i in {9..1} ; do wipefs --force --offset 0x1fe /dev/${DISK}${i} ; done
# for i in {9..1} ; do wipefs --force --all /dev/${DISK}${i} ; done
# wipefs --force --offset 0x1fe /dev/${DISK}
# wipefs --force --all /dev/${DISK}
```
```
# dd count=1 status=progress if=/dev/zero of=/dev/${DISK}
# dd bs=4M status=progress conv=fsync if=/dev/zero of=/dev/${DISK}
```
```
# dd count=1 status=progress if=/dev/zero of=/dev/${DISK}
# dd bs=4M status=progress conv=fsync if=/dev/random of=/dev/${DISK}
# dd bs=4M status=progress conv=fsync if=/dev/zero of=/dev/${DISK}
```
```
# shred --verbose --iterations=1 --random-source=/dev/random --zero /dev/${DISK}
```
<!-- ####################################################################### -->
```
# blkdiscard --verbose --force --secure /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
blkdiscard: BLKSECDISCARD: /dev/sda ioctl failed: Operation not supported
```
```
# blkdiscard --verbose --force --zeroout /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
/dev/sda: Zero-filled 120034123776 bytes from the offset 0
```
```
# blkdiscard --verbose --force /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
/dev/sda: Discarded 120034123776 bytes from the offset 0
```

<!-- ####################################################################### -->
#### SECURITY_ERASE
```
# hdparm --security-set-pass NULL /dev/${DISK}
# hdparm --security-erase NULL /dev/${DISK}
```

<!-- ####################################################################### -->
***
```
# udisks --detach /dev/${DISK}
```
***
<!-- ####################################################################### -->


<!-- ####################################################################### -->
<!-- ####################################################################### -->
## Links
* https://wiki.archlinux.org/title/Solid_state_drive/Memory_cell_clearing
* https://wiki.gentoo.org/wiki/Secure_wipe
* [differences between random and urandom](https://stackoverflow.com/questions/23712581/differences-between-random-and-urandom)
  * > For cryptographic purposes you should really use `/dev/random` because of nature of data it returns. Possible waiting should be considered as acceptable tradeoff for the sake of security, IMO. When you need random data fast, you should use `/dev/urandom` of course.
<!-- ####################################################################### -->
<!-- ####################################################################### -->


## Logs

<!-- ####################################################################### -->
#### SECURITY_ERASE

##### NULL
<!-- ####################################################################### -->
```
# hdparm --security-set-pass NULL /dev/${DISK}
security_password: ""
/dev/sdc:
 Issuing SECURITY_SET_PASS command, password="", user=user, mode=high

# hdparm --security-erase NULL /dev/${DISK}
security_password: ""
/dev/sdc:
 Issuing SECURITY_ERASE command, password="", user=user
```

##### PasSWorD
<!-- ####################################################################### -->
```
# hdparm --user-master u --security-set-pass PasSWorD /dev/${DISK}
security_password: "PasSWorD"
 Issuing SECURITY_SET_PASS command, password="PasSWorD", user=user, mode=high

# hdparm --user-master u --security-erase-enhanced PasSWorD /dev/${DISK}
security_password: "PasSWorD"
 Issuing SECURITY_ERASE command, password="PasSWorD", user=user
```
<!-- ####################################################################### -->
***
<!-- ####################################################################### -->
#### cryptsetup.log
```
# cryptsetup -v luksRemoveKey /dev/${DISK}1
Enter passphrase to be deleted: 
Key slot 0 unlocked.
Keyslot 0 is selected for deletion.

WARNING!
========
This is the last keyslot. Device will become unusable after purging this key.

Are you sure? (Type 'yes' in capital letters): YES
Key slot 0 removed.
Command successful.
```
<!-- ####################################################################### -->
```
# cryptsetup -v luksErase /dev/${DISK}1

WARNING!
========
This operation will erase all keyslots on device /dev/sdc1.
Device will become unusable after this operation.

Are you sure? (Type 'yes' in capital letters): YES
Command successful
```

<!-- ####################################################################### -->
***
<!-- ####################################################################### -->
#### blkdiscard.log
```
(ssd-ngff):~# blkdiscard --secure /dev/${DISK}
blkdiscard: BLKSECDISCARD: /dev/sda ioctl failed: Operation not supported

(ssd-ngff):~# blkdiscard --verbose --force --secure /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
blkdiscard: BLKSECDISCARD: /dev/sda ioctl failed: Operation not supported

(ssd-ngff):~# blkdiscard --verbose --force --zeroout --secure /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
blkdiscard: BLKSECDISCARD: /dev/sda ioctl failed: Operation not supported

(ssd-ngff):~# blkdiscard --verbose --force --secure --zeroout /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
/dev/sda: Zero-filled 120034123776 bytes from the offset 0
```
```
(ssd-ngff):~# blkdiscard --force /dev/${DISK}
blkdiscard: Operation forced, data will be lost

(ssd-ngff):~# blkdiscard --verbose /dev/${DISK}
/dev/sda: Discarded 120034123776 bytes from the offset 0

(ssd-ngff):~# blkdiscard --verbose --force /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
/dev/sda: Discarded 120034123776 bytes from the offset 0

(ssd-ngff):~# blkdiscard --verbose --force --zeroout /dev/${DISK}
blkdiscard: Operation forced, data will be lost!
/dev/sda: Zero-filled 120034123776 bytes from the offset 0

```

<!-- ####################################################################### -->
***
<!-- ####################################################################### -->
#### wipefs_gpt_luks2.log
```
# for i in {9..1} ; do wipefs --force --offset 0x1fe /dev/${DISK}${i} ; done
wipefs: error: /dev/sdc9: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc8: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc7: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc6: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc5: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc4: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc3: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc2: probing initialization failed: No such file or directory
wipefs: /dev/sdc1: offset 0x1fe not found
```
```
# for i in {9..1} ; do wipefs --force --all /dev/${DISK}${i} ; done
wipefs: error: /dev/sdc9: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc8: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc7: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc6: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc5: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc4: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc3: probing initialization failed: No such file or directory
wipefs: error: /dev/sdc2: probing initialization failed: No such file or directory
/dev/sdc1: 6 bytes were erased at offset 0x00000000 (crypto_LUKS): 4c 55 4b 53 ba be
/dev/sdc1: 6 bytes were erased at offset 0x00004000 (crypto_LUKS): 53 4b 55 4c ba be
```
```
# wipefs --force --offset 0x1fe /dev/${DISK}
/dev/sdc: 2 bytes were erased at offset 0x000001fe (PMBR): 55 aa
```
```
# wipefs --force --all /dev/${DISK}
/dev/sdc: 8 bytes were erased at offset 0x00000200   (gpt): 45 46 49 20 50 41 52 54
/dev/sdc: 8 bytes were erased at offset 0x4a85d55e00 (gpt): 45 46 49 20 50 41 52 54
```

<!-- ####################################################################### -->
***
<!-- ####################################################################### -->
#### shred.log
```
# shred --verbose --iterations=1 --zero /dev/mapper/luks2_${DISK}1
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...230MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...299GiB/299GiB 100%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...223MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...299GiB/299GiB 100%
```
```
# shred --verbose --iterations=1 --random-source=/dev/random --zero /dev/mapper/luks2_${DISK}1
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...198MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...299GiB/299GiB 100%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...202MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...299GiB/299GiB 100%
```
```
# shred --verbose --iterations=1 --random-source=/dev/urandom --zero /dev/mapper/luks2_${DISK}1
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...165MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...299GiB/299GiB 100%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...246MiB/299GiB 0%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...298GiB/299GiB 99%
shred: /dev/mapper/luks2_sdc1: pass 2/2 (000000)...299GiB/299GiB 100%
```

<!-- ####################################################################### -->
***
<!-- ####################################################################### -->
#### dd.log_urandom
```
# dd bs=4M status=progress conv=fsync if=/dev/urandom of=/dev/mapper/luks2_${DISK}1
  2709520384 bytes (2.7 GB, 2.5 GiB) copied,   22 s, 123  MB/s
 11450449920 bytes ( 11 GB,  11 GiB) copied,  126 s, 90.8 MB/s
 34737225728 bytes ( 35 GB,  32 GiB) copied,  396 s, 87.7 MB/s 
 68060971008 bytes ( 68 GB,  63 GiB) copied,  783 s, 86.9 MB/s
149380136960 bytes (149 GB, 139 GiB) copied, 1795 s, 83.2 MB/s
214018555904 bytes (214 GB, 199 GiB) copied, 2685 s, 79.7 MB/s
320017006592 bytes (320 GB, 298 GiB) copied, 4499 s, 71.1 MB/s
dd: error writing '/dev/mapper/luks2_sdc1': No space left on device
76308+0 records in
76307+0 records out
320054755328 bytes (320 GB, 298 GiB) copied, 4523.88 s, 70.7 MB/s
```

#### dd.log_random
```
# dd bs=4M status=progress conv=fsync if=/dev/random of=/dev/mapper/luks2_${DISK}1
  2353004544 bytes (2.4 GB, 2.2 GiB) copied,   21 s, 112  MB/s
 11970543616 bytes ( 12 GB,  11 GiB) copied,  133 s, 90.0 MB/s
 30396121088 bytes ( 30 GB,  28 GiB) copied,  346 s, 87.8 MB/s
 92224356352 bytes ( 92 GB,  86 GiB) copied, 1071 s, 86.1 MB/s
228149166080 bytes (228 GB, 212 GiB) copied, 2895 s, 78.8 MB/s
320012812288 bytes (320 GB, 298 GiB) copied, 4496 s, 71.2 MB/s
dd: error writing '/dev/mapper/luks2_sdc1': No space left on device
76308+0 records in
76307+0 records out
320054755328 bytes (320 GB, 298 GiB) copied, 4524.51 s, 70.7 MB/s
```

#### dd.log_null
```
# dd bs=4M status=progress conv=fsync if=/dev/zero of=/dev/mapper/luks2_${DISK}1
131491430400 bytes (131 GB, 122 GiB) copied, 1561 s, 84.2 MB/s
237661847552 bytes (238 GB, 221 GiB) copied, 3034 s, 78.3 MB/s
290585575424 bytes (291 GB, 271 GiB) copied, 3925 s, 74.0 MB/s
301763395584 bytes (302 GB, 281 GiB) copied, 4127 s, 73.1 MB/s
320042172416 bytes (320 GB, 298 GiB) copied, 4485 s, 71.4 MB/s
dd: error writing '/dev/mapper/luks2_sdc1': No space left on device
76308+0 records in
76307+0 records out
320054755328 bytes (320 GB, 298 GiB) copied, 4515 s, 70.9 MB/s
```

#### dd.log
```
# dd count=1 status=progress if=/dev/zero of=/dev/${DISK}
1+0 records in
1+0 records out
512 bytes copied, 0.342474 s, 1.5 kB/s
```


*****
<!-- ####################################################################### -->