<!-- ####################################################################### -->
## S.M.A.R.T.
> Self-Monitoring,  Analysis  and  Reporting Technology (SMART)
```
# smartctl -x /dev/${DISK}
```
```
# smartctl --attributes --log=selftest --log=selective /dev/${DISK}
# smartctl --capabilities /dev/${DISK} | grep -i 'test supported'
					Self-test supported.
					Conveyance Self-test supported.
					Selective Self-test supported.
```
```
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
```
# watch "smartctl -a /dev/${DISK}|grep progress -i -A 1"
```
* `[[ "$( smartctl -l selective /dev/${DISK} | awk '/^ *1/{print $4}' )" == "Self_test_in_progress" ]]; \`
  * `# smartctl -l selective /dev/${DISK} | awk '/^ *1/{print $4,$5,$6,$7}'`
  * `# smartctl -l  selftest /dev/${DISK} | awk '/^# 1/' | grep Extended | grep 'Self-test routine in progress'`

<!-- ####################################################################### -->
## BADBLOCKS
> badblocks - search a device for bad blocks
```
# badblocks -svw -t random -o /tmp/$( date +'%Y%m%d-%H%M%S' )_${DISK}_badblocks.svw-t_random /dev/${DISK}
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
# shred -v -n 0 -z /dev/mapper/${DISK}_plain && cmp -b /dev/zero /dev/mapper/${DISK}_plain
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...279MiB/299GiB 0%
shred: /dev/mapper/sdc_plain: pass 1/1 (000000)...298GiB/299GiB 99%
cmp: EOF on /dev/mapper/sdc_plain after byte 320072933376, in line 1

# cryptsetup -v luksClose ${DISK}_plain
Command successful.
```

<!-- ####################################################################### -->
## FS
```
util-linux-2.37.4-x86_64-3_slack15.0:sbin/mkfs
util-linux-2.37.4-x86_64-3_slack15.0:sbin/fsck
e2fsprogs-1.46.5-x86_64-1:sbin/mke2fs
e2fsprogs-1.46.5-x86_64-1:sbin/e2fsck
e2fsprogs-1.46.5-x86_64-1:sbin/fsck.ext4
e2fsprogs-1.46.5-x86_64-1:sbin/fsck.ext4dev

[*] mkfs - build a Linux filesystem
[*] mke2fs - create an ext2/ext3/ext4 file system
[*] fsck - check and repair a Linux filesystem
[*] e2fsck - check a Linux ext2/ext3/ext4 file system
```

```
# mkfs.ext4 -O 64bit -cc /dev/${DISK}
# fsck.ext4 -vcck /dev/${DISK}
# wipefs --force --offset 0x1fe /dev/${DISK}
# wipefs --force --all /dev/${DISK}
```

<!-- ####################################################################### -->
## F3
```
f3: f3 (Fight Flash Fraud)
f3:
f3: F3 is an open source Linux software to test flash memory capacity.
f3:
f3: F3 is composed of two binaries: f3write, and f3read. f3write fills a
f3: file system up with 1GB files named NNNN.fff, where N is a number,
f3: whereas, f3read validates those files.  If the content of all NNNN.fff
f3: files is valid, the memory is fine.  The last file may be less than
f3: 1GB since f3write takes all available space for data.
f3:
f3: Project URL: http://oss.digirati.com.br/f3/
```
```
# DISK=sdc
# [ ! -d /tmp/${DISK}1 ] && mkdir -p /tmp/${DISK}1
# mount /dev/${DISK}1 /tmp/${DISK}1
# \
dd if=/dev/zero of=tempfile bs=1M count=1024 oflag=direct ; sync && sleep 20s && \
dd if=tempfile of=/dev/null bs=1M count=1024 iflag=direct ; sync && sleep 20s && \
rm -v tempfile && sync && sleep 20s && echo -e "\
--------------------------------------------------------------------------------" \
&& echo -e ">$( hdparm -t /dev/${DISK} | grep 'Timing buffered disk reads:' )" \
&& echo -e "\
--------------------------------------------------------------------------------" \
&& f3probe --destructive --time-ops /dev/${DISK} && echo -e "\
--------------------------------------------------------------------------------"
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 49.8716 s, 21.5 MB/s
1073741824 bytes (1.1 GB, 1.0 GiB) copied, 24.2691 s, 44.2 MB/s
--------------------------------------------------------------------------------
> Timing buffered disk reads: 114 MB in  3.04 seconds =  37.47 MB/sec
--------------------------------------------------------------------------------
Good news: The device `/dev/sdc' is the real thing

Device geometry:
	         *Usable* size: 14.84 GB (31116288 blocks)
	        Announced size: 14.84 GB (31116288 blocks)
	                Module: 16.00 GB (2^34 Bytes)
	Approximate cache size: 0.00 Byte (0 blocks), need-reset=no
	   Physical block size: 512.00 Byte (2^9 Bytes)

Probe time: 1'38"
 Operation: total time / count = avg time
      Read: 408.9ms / 4814 = 84us
     Write: 1'35" / 4192321 = 22us
     Reset: 0us / 1 = 0us
--------------------------------------------------------------------------------
```





<!-- ####################################################################### -->
## Links
* https://wiki.archlinux.org/title/Badblocks
* https://wiki.archlinux.org/title/S.M.A.R.T.
* https://wiki.bitplan.com/index.php/Bad_Block_Howto


<!-- ####################################################################### -->
## Logs

### Seagate Laptop HDD
```
# smartctl -x /dev/${DISK}
Model Family:     Seagate Laptop HDD
Device Model:     ST320LT012
User Capacity:    320,072,933,376 bytes [320 GB]
Sector Sizes:     512 bytes logical, 4096 bytes physical
Rotation Rate:    5400 rpm
Form Factor:      2.5 inches
SATA Version is:  SATA 2.6, 3.0 Gb/s (current: 3.0 Gb/s)
[...]
Short self-test routine recommended polling time:      (   1) minutes.
Extended self-test routine recommended polling time:   (  81) minutes.
Conveyance self-test routine recommended polling time: (   2) minutes.
```

##### badblocks.log

***
```
# badblocks -vs /dev/${DISK}
Checking blocks 0 to 312571223
[...]
Checking for bad blocks (read-only test):   0.81% done,    0:30 elapsed. (0/0/0 errors)
Checking for bad blocks (read-only test):  17.75% done,   10:46 elapsed. (0/0/0 errors)
Checking for bad blocks (read-only test):  76.72% done,   52:07 elapsed. (0/0/0 errors)
Checking for bad blocks (read-only test):  86.02% done, 1:00:18 elapsed. (0/0/0 errors)
Checking for bad blocks (read-only test):  99.92% done, 1:14:04 elapsed. (0/0/0 errors)
[...]
Checking for bad blocks (read-only test): done                                                 
Pass completed, 0 bad blocks found. (0/0/0 errors)
```
***

***
```
# badblocks -vsn /dev/${DISK}
Checking for bad blocks in non-destructive read-write mode
From block 0 to 312571223
Checking for bad blocks (non-destructive read-write test)
[...]
Testing with random pattern:   2.31% done,    24:07 elapsed. (0/0/0 errors)
Testing with random pattern:   7.70% done,  1:18:48 elapsed. (0/0/0 errors)
Testing with random pattern:  13.38% done,  2:16:35 elapsed. (0/0/0 errors)
Testing with random pattern:  20.03% done,  3:24:42 elapsed. (0/0/0 errors)
Testing with random pattern:  25.54% done,  4:21:51 elapsed. (0/0/0 errors)
Testing with random pattern:  50.03% done,  8:36:09 elapsed. (0/0/0 errors)
Testing with random pattern:  99.67% done, 17:36:54 elapsed. (0/0/0 errors)
[...]
Testing with random pattern: done                                                 
Pass completed, 0 bad blocks found. (0/0/0 errors)
```

***
```
# badblocks -vsw -t random /dev/${DISK}
Checking for bad blocks in read-write mode
From block 0 to 312571223

[...]
Testing with random pattern: 50.24% done, 32:11 elapsed. (0/0/0 errors)
Testing with random pattern: done

[...]
Reading and comparing:  26.21% done, 1:30:25 elapsed. (0/0/0 errors)
Reading and comparing: done                                                 

Pass completed, 0 bad blocks found. (0/0/0 errors)

```
***

***
```
# badblocks -vsw /dev/${DISK}
Checking for bad blocks in read-write mode
From block 0 to 312571223

Testing with pattern 0xaa: done                                                 
Reading and comparing: done  
                                               
Testing with pattern 0x55: done                                                 
Reading and comparing: done
                                                 
Testing with pattern 0xff: done                                                 
Reading and comparing: done
                                                 
Testing with pattern 0x00: done                                                 
Reading and comparing: done
                                                 
Pass completed, 0 bad blocks found. (0/0/0 errors)
```
***

##### ext2-check.log

***
```
# mkfs.ext2 -cc /dev/${DISK}
mke2fs 1.46.5 (30-Dec-2021)
Creating filesystem with 78142806 4k blocks and 19537920 inodes
Filesystem UUID: 33b1e9eb-6a6f-41ed-8b40-1e5c36e77748
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616

Testing with pattern 0xaa: done                                                 
Reading and comparing: done                                                 
Testing with pattern 0x55: done                                                 
Reading and comparing: done                                                 
Testing with pattern 0xff: done                                                 
Reading and comparing: done                                                 
Testing with pattern 0x00: done                                                 
Reading and comparing: done                                                 

Allocating group tables: done                            
Writing inode tables: done                            
Writing superblocks and filesystem accounting information: done
```
***

***
```
# fsck.ext2 -vcck /dev/${DISK}
e2fsck 1.46.5 (30-Dec-2021)
Checking for bad blocks (non-destructive read-write test)
[...]
Testing with random pattern:   5.55% done,   20:41 elapsed. (0/0/0 errors)
Testing with random pattern:  90.98% done, 6:00:09 elapsed. (0/0/0 errors)
Testing with random pattern:  92.57% done, 6:07:21 elapsed. (0/0/0 errors)
Testing with random pattern:  96.48% done, 6:25:31 elapsed. (0/0/0 errors)
[...]
Testing with random pattern: done                                                 
/dev/sdc: Updating bad block inode.
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure                                           
Pass 3: Checking directory connectivity                                        
Pass 4: Checking reference counts
Pass 5: Checking group summary information                                     
                                                                               
/dev/sdc: ***** FILE SYSTEM WAS MODIFIED *****

          11 inodes used (0.00%, out of 19537920)
           0 non-contiguous files (0.0%)
           0 non-contiguous directories (0.0%)
             # of inodes with ind/dind/tind blocks: 0/0/0
     1242296 blocks used (1.59%, out of 78142806)
           0 bad blocks
           1 large file

           0 regular files
           2 directories
           0 character device files
           0 block device files
           0 fifos
           0 links
           0 symbolic links (0 fast symbolic links)
           0 sockets
------------
           2 files
```
***

#### FS-check

##### ext4-check.log

***
```
# mkfs.ext4 -O 64bit -cc /dev/${DISK}
mke2fs 1.46.5 (30-Dec-2021)
Creating filesystem with 78142806 4k blocks and 19537920 inodes
Filesystem UUID: ea9e19ba-33ce-4f79-af3b-c34d99af9e92
Superblock backups stored on blocks: 
	32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
	4096000, 7962624, 11239424, 20480000, 23887872, 71663616
                                                
Testing with pattern 0xaa: done                
Reading and comparing: done                                                 
Testing with pattern 0x55: done                                                 
Reading and comparing: done                                                 
Testing with pattern 0xff: done                                                 
Reading and comparing: done                  
Testing with pattern 0x00: done 
[...]
Reading and comparing:  99.90% done, 16:41:19 elapsed. (0/0/0 errors)
[...]
Testing with pattern 0x00: done                                                 
Reading and comparing: done                                                 
Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (262144 blocks): done
Writing superblocks and filesystem accounting information: done
```
***

***
```
# fsck.ext4 -vcck /dev/${DISK}
e2fsck 1.46.5 (30-Dec-2021)
Checking for bad blocks (non-destructive read-write test)
[...]
Testing with random pattern:   0.04% done,     0:17 elapsed. (0/0/0 errors)
Testing with random pattern:  10.39% done,  1:13:56 elapsed. (0/0/0 errors)
Testing with random pattern:  29.77% done,  3:33:01 elapsed. (0/0/0 errors)
Testing with random pattern:  51.45% done,  6:20:31 elapsed. (0/0/0 errors)
Testing with random pattern:  77.01% done,  9:59:42 elapsed. (0/0/0 errors)
Testing with random pattern:  95.67% done, 12:42:11 elapsed. (0/0/0 errors)
[...]
Testing with random pattern: done                                                 
/dev/sdc: Updating bad block inode.
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure                                           
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information                                     
                                                                               
/dev/sdc: ***** FILE SYSTEM WAS MODIFIED *****

          11 inodes used (0.00%, out of 19537920)
           0 non-contiguous files (0.0%)
           0 non-contiguous directories (0.0%)
             # of inodes with ind/dind/tind blocks: 0/0/0
             Extent depth histogram: 2/1
     1505049 blocks used (1.93%, out of 78142806)
           0 bad blocks
           1 large file

           0 regular files
           2 directories
           0 character device files
           0 block device files
           0 fifos
           0 links
           0 symbolic links (0 fast symbolic links)
           0 sockets
------------
           2 files
```
***
