## df:
```
/dev/sdc2       1.2T  937G  165G  86% /run/media/hlechner/PTR2
/dev/sdc3       684G   76G  609G  12% /run/media/hlechner/PTR3
```

## fdisk:
```
# fdisk -l /dev/sdc
Disk /dev/sdc: 2.7 TiB, 3000592982016 bytes, 5860533168 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: dos
Disk identifier: 0x00000000

Device     Boot      Start        End    Sectors   Size Id Type
/dev/sdc1  *            63 1953118439 1953118377 931.3G 83 Linux
/dev/sdc2       1953550336 4426932223 2473381888   1.2T 83 Linux
/dev/sdc3       4294967295 5728567294 1433600000 683.6G  7 HPFS/NTFS/exFAT

Partition 1 does not start on physical sector boundary.
Partition 3 does not start on physical sector boundary.
```

## cfdisk:
```
                                                                                                                Disk: /dev/sdc
                                                                                            Size: 2.7 TiB, 3000592982016 bytes, 5860533168 sectors
                                                                                                      Label: dos, identifier: 0x00000000

    Device                        Boot                                            Start                           End                       Sectors                      Size                    Id Type
>>  /dev/sdc1                     *                                                  63                    1953118439                    1953118377                    931.3G                    83 Linux                                     
    Free space                                                               1953120256                    1953550335                        430080                      210M
    /dev/sdc2                                                                1953550336                    4426932223                    2473381888                      1.2T                    83 Linux
    /dev/sdc3                                                                4294967295                    5728567294                    1433600000                    683.6G                     7 HPFS/NTFS/exFAT
    Free space                                                               5728567296                    5860533167                     131965872                     62.9G
```
```
The size of this disk is 2.7 TiB (3000592982016 bytes). DOS partition table format can not be used on drives for volumes larger than 2199023255040 bytes for 512-byte sectors. Use GUID partition table format (GPT).
```

## /proc/partitions:
```
# cat /proc/partitions 
major minor  #blocks  name

   8        0  468851544 sda
   8        1     979933 sda1
   8        2   29294527 sda2
   8        4  136721182 sda4
   8        5   78124063 sda5
   8        6  223731742 sda6
   8       16   62566400 sdb
   8       17   62564118 sdb1
   8       32 2930266584 sdc
   8       33  976559188 sdc1
   8       34 1236690944 sdc2
   8       35  716800000 sdc3
  11        0    1048575 sr0
```

## gparted:
![](https://cloud.githubusercontent.com/assets/11244067/22981218/faa3f936-f382-11e6-8970-07f8a4558192.png)
![](https://cloud.githubusercontent.com/assets/11244067/22981338/518858e6-f383-11e6-8bd0-1606ef6eb5b4.png)
![](https://cloud.githubusercontent.com/assets/11244067/22981452/98075498-f383-11e6-9c9a-3f7bc8f8b5cd.png)

## testdisk:
```
Hint: EFI GPT partition table type has been detected.
```

[Intel] - Quick Search:
```
TestDisk 7.0, Data Recovery Utility, April 2015
Christophe GRENIER <grenier@cgsecurity.org>
http://www.cgsecurity.org

Disk /dev/sdc - 3000 GB / 2794 GiB - CHS 364801 255 63
     Partition               Start        End    Size in sectors
>* Linux                    0   1  1 121575 254 63 1953118377 [PTR1]
 P Linux                121602 225 32 275563 200 29 2473381888 [PTR2]
 P HPFS - NTFS          275563 200 30 364801  66  1 1433600000
```

[EFI GPT] - Deep Search:

![](https://cloud.githubusercontent.com/assets/11244067/23040338/192efac2-f478-11e6-9574-73a700ff9dd2.png)
```
TestDisk 7.0, Data Recovery Utility, April 2015
Christophe GRENIER <grenier@cgsecurity.org>
http://www.cgsecurity.org

Disk /dev/sdc - 3000 GB / 2794 GiB - CHS 364801 255 63

The harddisk (3000 GB / 2794 GiB) seems too small! (< 7020022 TB / 6384673 TiB)
Check the harddisk size: HD jumpers settings, BIOS detection...

The following partitions can't be recovered:
     Partition               Start        End    Size in sectors
>  MS Data               1978472745 12443955294065815 12443953315593070
   MS Data               2065277635 13710981743072723 13710979677795088 [(%d stripes (%d substripes) of %lx)
   MS Data               2075004763 13710981752799851 13710979677795088 [(%d stripes (%d substripes) of %lx)
   MS Data               5860532223 7294132222 1433600000







[ Continue ]
btrfs blocksize=2362889891 Backup superblock, 6371304 TB / 5794667 TiB
```