# How to setup automatic snapshots on a Linux ZFS pool

Lets say you have an hypervisor with a VM. The OS resides in `/largepool/base-100-disk-0`. To persist data in an isolated fashion, you've provided it with a different volume on a different pool: `/smallpool/data`.

## Listing current ZFS pools
```bash
# zfs list
NAME                        USED  AVAIL     REFER  MOUNTPOINT
largepool                   735G  2.29T      205K  /largepool
largepool/base-100-disk-0  7.69G  2.29T     7.69G  /largepool/base-100-disk-0
smallpool                  52.8M  2.11T      192K  /smallpool
smallpool/data             49.5M  2.11T      280K  /smallpool/data
```

## Listing ZFS snapshots, an empty list for now...
```bash
# zfs list -t snapshot
NAME                                                   USED  AVAIL     REFER  MOUNTPOINT
```

