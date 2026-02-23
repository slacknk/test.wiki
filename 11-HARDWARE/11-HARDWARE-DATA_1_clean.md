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

## LUKS2
```
# cryptsetup -v --type luks2 --allow-discards luksOpen /dev/${DISK}1 luks2_${DISK}1
# wipefs --force --offset 0x1fe /dev/mapper/luks2_${DISK}1
# wipefs --force --all /dev/mapper/luks2_${DISK}1
```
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
# shred --verbose --random-source=/dev/random --iterations=1 --zero /dev/mapper/luks2_${DISK}1
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...
shred: /dev/mapper/luks2_sdc1: pass 1/2 (random)...198MiB/299GiB 0%
```
```
# shred --verbose --random-source=/dev/urandom --iterations=1 --zero /dev/mapper/luks2_${DISK}1

```
# cryptsetup -v --type luks2 luksClose luks2_${DISK}1
# udisks --detach /dev/sdc


## Disk




## Links
* [differences between random and urandom](https://stackoverflow.com/questions/23712581/differences-between-random-and-urandom)
  * > For cryptographic purposes you should really use `/dev/random` because of nature of data it returns. Possible waiting should be considered as acceptable tradeoff for the sake of security, IMO. When you need random data fast, you should use `/dev/urandom` of course.

***


