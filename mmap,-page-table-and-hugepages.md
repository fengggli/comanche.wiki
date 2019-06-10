* example output using pmap -XX pid:
```
18940:   ./testcli
         Address Perm     Offset Device    Inode  Size KernelPageSize MMUPageSize  Rss Pss Shared_Clean Shared_Dirty Private_Clean Private_Dirty Referenced Anonymous LazyFree AnonHugePages ShmemPmdMapped Shared_Hugetlb Private_Hugetlb Sw
ap SwapPss Locked                               VmFlagsMapping
       600000000 rw-p   00000000  00:0e   388315  2048           2048        2048    0   0            0            0             0             0          0         0        0             0              0              0            2048
 0       0      0             rd wr mr mw me de ht sd  anon_hugepage (deleted)
       700000000 rw-p 2738200000  00:06      338   980              4           4    0   0            0            0             0             0          0         0        0             0              0              0               0
 0       0      0 rd wr mr mw me pf io de ac ar dd sd  mcas
```

* page table hierarchy : https://lwn.net/Articles/117749/
* kernel documentation of hugepage: https://www.kernel.org/doc/Documentation/vm/hugetlbpage.txt
  * _Also, it is important to note that no such mount command is required if
applications are going to use only shmat/shmget system calls or mmap with
MAP_HUGETLB.  For an example of how to use mmap with MAP_HUGETLB see map_hugetlb
below._
* This is an example of how we can use huge page in kernel module (https://lkml.org/lkml/2009/9/14/18)
* the [hugetlb_file_setup](https://elixir.bootlin.com/linux/v4.2/ident/hugetlb_file_setup) call is used in :
  * /mm/map
  * /ipc/shm
