# RAM - Random-access memory
* [How to interpret the parameters in a DIMM datasheet?](https://superuser.com/questions/1213920/how-to-interpret-the-parameters-in-a-dimm-datasheet)
* [Why my two new memories have the exactly same serial numbers? :(](https://forums.macrumors.com/threads/why-my-two-new-memories-have-the-exactly-same-serial-numbers.1160134/)

```
# dmidecode --type memory
# dmidecode --type 17
# dmidecode --type 17 | grep 'Serial Number'
```
```
# inxi -mxxx -z
Memory:    RAM: total: 15.53 GiB used: 3.87 GiB (24.9%) 
           Array-1: capacity: 16 GiB slots: 2 EC: None max module size: 8 GiB 
           Device-1: JDIMM1 size: 8 GiB info: single-bank speed: 1600 MHz type: DDR3 detail: synchronous bus width: 64 bits 
           total: 64 bits manufacturer: Samsung part-no: M471B1G73BH0-YK0 serial: <filter> 
           Device-2: JDIMM2 size: 8 GiB info: single-bank speed: 1600 MHz type: DDR3 detail: synchronous bus width: 64 bits 
           total: 64 bits manufacturer: Samsung part-no: M471B1G73BH0-YK0 serial: <filter> 
```

## DDR4
* G.SKILL [DDR4-3200 CL14-14-14-34 1.35V 32GB (2x16GB)](https://www.gskill.com/search?keywords=F4-3200C14D-32) (Non-ECC / Samsung 2R)

> [Does G.SKILL make ECC memory modules?](https://www.gskill.com/faq)
>> Based on the JEDEC standard, DDR5 ICs used in DDR5 U-DIMM memory modules include on-die ECC support.
>> Currently, DDR4/DDR3/DDR2/DDR U-DIMM memory modules do not have ECC support.
>> Starting from March 2023, G.SKILL offers overclocked performance DDR5 R-DIMM memory modules, which has side-band ECC support, as well as on-die ECC included in DDR5 ICs (as defined in JEDEC standard).


### DDR4-ECC/AM4
https://community.amd.com/t5/processors/ryzen-5000-series-ecc-support/td-p/428780
> AMD support was contacted.  After a second direct question it got answered:
> "yes, Ryzen 5000 series will support ECC but it also depend on the motherboard please check with them."



[![](https://i.stack.imgur.com/vTlFj.jpg)](https://superuser.com/questions/893560/how-do-i-tell-if-my-memory-is-ecc-or-non-ecc)



## ECC - Error correction code
* [MemTest86 - ECC Technical Details](https://www.memtest86.com/ecc.htm)
* [ECC Memory & AMD’s Ryzen – A Deep Dive - Hardware Canucks](https://hardwarecanucks.com/cpu-motherboard/ecc-memory-amds-ryzen-deep-dive/)
* [Linux Kernel Patch to Support ECC Memory on AMD Ryzen 5000 APUs](https://blog.zorinaq.com/ecc-on-amd-cezanne/)
* [The mystery of ECC support on non x OEM 5000 series Ryzen CPUs](https://forum.level1techs.com/t/the-mystery-of-ecc-support-on-non-x-oem-5000-series-ryzen-cpus/197736)
* [Неофициальная поддержка ECC (память с коррекцией ошибок) процессорами AMD](https://forum.ixbt.com/topic.cgi?id=8:26121)
* [How would you verify that ECC memory works on your Ryzen system?](https://www.reddit.com/r/realAMD/comments/lcsdxq/how_would_you_verify_that_ecc_memory_works_on/)

### Why
* [Linus Torvalds On The Importance Of ECC RAM, Calls Out Intel's "Bad Policies" Over ECC](https://www.phoronix.com/news/Linus-Torvalds-ECC)
* [ECC matters](https://news.ycombinator.com/item?id=25622322) [(realworldtech.com)](https://www.realworldtech.com/forum/?threadid=198497&curpostid=198647)
* [Non-ECC Memory Corrupted My Hard Drive Image - This Is Why ECC Memory Is So Important](https://www.youtube.com/watch?v=0itrM7t4l34) [RobertElderSoftware]


### Examples
* Samsung [ECC UDIMM / ECC SODIMM](https://semiconductor.samsung.com/dram/module/ecc-udimm-ecc-sodimm/)
  * [M391A2K43DB1-CWE](https://semiconductor.samsung.com/dram/module/ecc-udimm-ecc-sodimm/m391a2k43db1-cwe/)
* Kingston [Server Premier](https://www.kingston.com/en/memory/server-premier/)
  * [DDR4 3200MT/s ECC Unbuffered DIMM](https://www.kingston.com/en/memory/server-premier/ddr4-3200mts-ecc-unbuffered-dimm)
    * KSM32ED8/32ME - [Micron](https://media.kingston.com/pcn/PCN_KSM32ED8_32ME_P.pdf) (Phase Out for End of Life)

### MSI
* > [На МЯСных АМ4 платах ECC функционал не реализован. В отличии от ГИГи, Асуса, АсРока](https://forum.ixbt.com/topic.cgi?id=9:70435)
  * [WARNING! X470 GAMING PLUS] [MSI Support ECC](https://hardwarecanucks.com/forum/threads/ecc-memory-amds-ryzen-a-deep-dive-comment-thread.75041/page-8)
  * [b550-pro vdh motherboard](https://forums.truenas.com/t/truenas-idle-power-savings-zen-3-ryzen-cpus-ecc-ram-and-kill-a-watt-an-adventure-begins/11848)

[![](https://forums.truenas.com/uploads/default/original/2X/0/0d613af23f0d8c1ddec12265e70339fb8c792980.png)](https://forums.truenas.com/t/truenas-idle-power-savings-zen-3-ryzen-cpus-ecc-ram-and-kill-a-watt-an-adventure-begins/11848)

