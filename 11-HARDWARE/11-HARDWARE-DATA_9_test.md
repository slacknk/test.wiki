## BADBLOCKS
> badblocks - search a device for bad blocks
```
DISK="sda"
```

> `-v     Verbose mode.  Will write the number of read errors, write errors and data- corruptions to stderr.`
> `-s     Show the progress of the scan by writing out rough percentage completion of the current badblocks pass over the disk.  Note that badblocks may do multiple test passes over the disk, in particular if the -p or -w option is requested by the user.`
```
# badblocks -vs /dev/${DISK}
```

> `-n     Use non-destructive read-write mode.  By default only a non-destructive read-only test is done.  This option must not be combined with the -w option, as they are mutually exclusive.`
```
# badblocks -vs -n /dev/${DISK}
```

> `-w     Use  write-mode  test.  With this option, badblocks scans for bad blocks by writing some patterns (0xaa, 0x55, 0xff, 0x00) on every block of the device, reading every block and comparing the contents.  This option may not be combined with the -n option, as they are mutually exclusive.`
```
# badblocks -vs -w -t random /dev/${DISK}
# badblocks -vs -n /dev/${DISK}
```












## Links
* https://wiki.archlinux.org/title/Badblocks >
* https://wiki.archlinux.org/title/S.M.A.R.T. >
* https://wiki.bitplan.com/index.php/Bad_Block_Howto >
