Welcome to the h5f wiki!

# About

  h5f uses file system (e.g., fuse or ffs ) directly to store data.

# User Guide

## Usage

```
h5f in.h5 out.ffs
h5f in.h5 out.ext4
h5f in.h5 out.qcow2
h5f in.h5 out.vmdk
```

Vice versa.

## Raw
  Create an image file. This will become the new HDF5 file that has datasets, attributes, and groups.

```
$dd if=/dev/zero of=filename.img bs=1M count=512
512+0 records in
512+0 records out
536870912 bytes (537 MB, 512 MiB) copied, 0.186659 s, 2.9 GB/s
$ls
filename.img
```

  Create ext4 file system that supports journaling.

```
$ mkfs.ext4 filename.img
mke2fs 1.47.0 (5-Feb-2023)
Discarding device blocks: done
Creating filesystem with 131072 4k blocks and 32768 inodes
Filesystem UUID: bc5e8d71-a9e8-461e-95ed-838405b86676
Superblock backups stored on blocks:
        32768, 98304

Allocating group tables: done
Writing inode tables: done
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done
```

  Use h5f library to store data.

# FAQ
