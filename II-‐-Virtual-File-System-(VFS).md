# A new important abstraction layer to understand about the Linux Kernel

“*The *Virtual File System* (also known as the Virtual Filesystem Switch) is the software layer in the kernel that provides the filesystem interface to userspace programs. It also provides an **abstraction** within the kernel which allows different filesystem implementations to coexist.*”

— [Official Linux Kernel documentation - Overview of the Linux Virtual File System](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#introduction:~:text=The%20Virtual,coexist)

In other words, the VFS is a kernel component that handles all system calls related to ***files*** and ***filesystem***. I see it as an internal API of the kernel, that allows multiple *filesystem* to coesxist and used into the same syscall interface. VFS takes care about caching, buffer management, pathname resolution, etc… We will see more in-depth how it works and how to use it in this chapter. We will see each concept of the VFS.

And before everything, we can ask a legit question: how can we implement a *filesystem* using the VFS? The answer is simple, we need to implement a *filesystem* **driver** that will be used by the VFS. The VFS will use our *filesystem* **driver** to handle all the system calls related to files and directories.

> For some documentation about *drivers* in Linux: [github/Nimpoo/little-penguin-1 - Wiki - Misc Character Device Driver](https://github.com/Nimpoo/little-penguin-1/wiki/Assignment-05)

![High-level overview of how VFS works](assets/VFS_overview.png)

> Image from [Tymofii's blog post about building an in-memory filesystem driver from scratch](https://timofey256.github.io/blog/2025/fsys-driver/)

## Superblock

“*A superblock object represents a mounted filesystem.*”

— [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #The Superblock Object](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#the-superblock-object:~:text=A%20superblock%20object%20represents%20a%20mounted%20filesystem)
<details>
  <summary><code>struct super_operations</code>:</summary>

```c
struct super_operations {
        struct inode *(*alloc_inode)(struct super_block *sb);
        void (*destroy_inode)(struct inode *);
        void (*free_inode)(struct inode *);

        void (*dirty_inode) (struct inode *, int flags);
        int (*write_inode) (struct inode *, struct writeback_control *wbc);
        int (*drop_inode) (struct inode *);
        void (*evict_inode) (struct inode *);
        void (*put_super) (struct super_block *);
        int (*sync_fs)(struct super_block *sb, int wait);
        int (*freeze_super) (struct super_block *sb,
                                enum freeze_holder who);
        int (*freeze_fs) (struct super_block *);
        int (*thaw_super) (struct super_block *sb,
                                enum freeze_wholder who);
        int (*unfreeze_fs) (struct super_block *);
        int (*statfs) (struct dentry *, struct kstatfs *);
        void (*umount_begin) (struct super_block *);

        int (*show_options)(struct seq_file *, struct dentry *);
        int (*show_devname)(struct seq_file *, struct dentry *);
        int (*show_path)(struct seq_file *, struct dentry *);
        int (*show_stats)(struct seq_file *, struct dentry *);

        ssize_t (*quota_read)(struct super_block *, int, char *, size_t, loff_t);
        ssize_t (*quota_write)(struct super_block *, int, const char *, size_t, loff_t);
        struct dquot **(*get_dquots)(struct inode *);

        long (*nr_cached_objects)(struct super_block *,
                                struct shrink_control *);
        long (*free_cached_objects)(struct super_block *,
                                struct shrink_control *);
};
```

</details>

---

The superblock can represent the *filesystem* instance. The superblock contains **informations about the *filesystem* instance**, such as the block size, group size, the root inode or the filesystem file, it stores the overall filesystem layout in the disk.

> We will see about these later :thumbsup:

The superblock is present both on storage inside the *filesystem* (which means that the superblock is stored on disk) and in memory (which means that the superblock is loaded into memory when the *filesystem* is mounted).

More exactly, the superblock starts at an offset of 1024 bytes from the beginning of the disk, and spans 1024 bytes in size. It's even possible to extract the superblock of a disk using the `dd` command, for example:

```bash
dd if=/dev/sda3 of=superblock.dat bs=1024 count=1 skip=1 status=progress
```

- `dd` (for **D**ata **D**efinition) is a command-line utility for Unix and Unix-like operating systems whose primary purpose is to convert and copy files. It's kindly the same as `cp` command, but it has more options and is more powerful, this command is mostly used for low-level operations, such as creating disk images, copying raw data from one device to another, and creating backups of entire disks or partitions. (A legend says that `dd` stands for **D**isk **D**estroyer, if you don't really know what you are doing with it on a disk, you can destroy it easily with this command)
- `if=/dev/sda3` is the input file, which is the third partition of the first hard disk (sda) in the system. This is the source from which data will be read.
- `of=superblock.dat` is the output file, which is the file where the extracted superblock will be saved. In this case, the superblock will be saved to a file named `superblock.dat`.
- `bs=1024` sets the block size to 1024 bytes (1 kilobyte). This means that `dd` will read and write data in chunks of 1024 bytes at a time.
- `count=1` specifies that only **one block** of data (1024 bytes) should be copied. This is because the superblock is typically 1024 bytes in size, so we only need to read **one block** to extract it.
- `skip=1` tells `dd` to skip the first block (1024 bytes) of the input file before starting to copy data. This is because the superblock is located at an offset of 1024 bytes from the beginning of the disk, so we need to skip the first block to reach it.
- `status=progress` is an option that tells `dd` to display progress information while it is running. Only esthetic.

And if we try to read the superblock:

```bash
$ cat superblock.dat
�"���"3��� ���j���j���S��,}h
                            <�k�ݘx�F��U�PO/�r�.:�B�����/1�@
                                                           �,}h
�@�  �/�L�ڄ��
$ 
```

Yeah no, not a good idea. We should use `hexdump`, a command-line utility that displays the contents of a file in hexadecimal format, which is more suitable for viewing binary data like the superblock.

```bash
$ hexdump -C superblock.dat
00000000  00 80 22 00 00 00 8a 00  93 19 06 00 8d 11 22 00  |.."...........".|
00000010  33 f1 17 00 00 00 00 00  02 00 00 00 02 00 00 00  |3...............|
00000020  00 80 00 00 00 80 00 00  00 20 00 00 a2 c2 e8 6a  |......... .....j|
00000030  d3 c2 e8 6a ee 00 ff ff  53 ef 01 00 01 00 00 00  |...j....S.......|
00000040  80 2c 7d 68 00 00 00 00  00 00 00 00 01 00 00 00  |.,}h............|
00000050  00 00 00 00 0b 00 00 00  00 01 00 00 3c 00 00 00  |............<...|
00000060  c6 02 00 00 6b 04 00 00  8e dd 98 78 13 ee 46 97  |....k......x..F.|
00000070  8a 55 92 50 1d ef 08 4f  00 00 00 00 00 00 00 00  |.U.P...O........|
00000080  00 00 00 00 00 00 00 00  2f 00 00 00 00 00 00 00  |......../.......|
00000090  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
000000c0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 fd 03  |................|
000000d0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000000e0  08 00 00 00 00 00 00 00  00 00 00 00 f0 72 b4 2e  |.............r..|
000000f0  3a a4 42 ed b1 8c b3 a5  2f 31 e5 bd 01 01 40 00  |:.B...../1....@.|
00000100  0c 00 00 00 00 00 00 00  80 2c 7d 68 0a f3 01 00  |.........,}h....|
00000110  04 00 00 00 00 00 00 00  00 00 00 00 00 40 00 00  |.............@..|
00000120  03 84 18 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000130  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000140  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 04  |................|
00000150  00 00 00 00 00 00 00 00  00 00 00 00 20 00 20 00  |............ . .|
00000160  01 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000170  00 00 00 00 04 01 00 00  c9 2f bc 04 00 00 00 00  |........./......|
00000180  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
00000240  00 00 00 00 00 00 00 00  4c 9a 02 00 00 00 00 00  |........L.......|
00000250  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
*
000003f0  00 00 00 00 00 00 00 00  00 00 00 00 da 84 d6 df  |................|
00000400
$ 
```

It's a little more readable now, but still not very useful. We have to understand the structure of a superblock to make sense of it, and see what information we can extract from it.

So if we go read the official Linux Kernel doc, we have a page dedicated to the superblock, showing the table of the superblock structure:

- offset
- size
- name
- description

Here's the link: [Official Linux Kernel documentation - Superblock](https://docs.kernel.org/next/filesystems/ext4/super.html).

Let's take a look at just some of interesting fields of the superblock:

| Offset | Size | Name               | Represent        | Description                                |
|--------|------|--------------------|-------------     |--------------------------------------------|
| 0x4    | 32   | s_blocks_count_lo  | Block count      | Total block count.                         |
| 0x18   | 32   | s_log_block_size   | Block size       | Block size is 2 ^ (10 + s_log_block_size). |
| 0x20   | 32   | s_blocks_per_group | Blocks per group | Blocks per group.                          |
| 0x28   | 32   | s_inodes_per_group | Inodes per group | Inodes per group.                          |
| 0x58   | 16   | s_inode_size       | Inode size       | Size of inode structure, in bytes.         |

We know now, which information is located at which offset in the superblock. Let's try to extract some of these information with `hexdump`, and try to understand what they mean. We can run this `hexdump` command for dumping the `s_log_block_size` field from the superblock:

```bash
hexdump -e '"s_log_block_size: " /4 "%d\n"' -s 0x18 -n 4 superblock.dat
```

- `-e` option is used to specify a format string for the output. In this case, the format string is `"s_log_block_size: " /4 "%d\n"`, which means that we want to print the string `"s_log_block_size: "` followed by a 4-byte integer in decimal format (`%d`), and then a newline character (`\n`).
- `-s 0x18` option is used to **specify the starting offset** for the hexdump. In this case, we want to start reading the file at offset `0x18`, which is where the `s_log_block_size` field is located in the superblock.
- `-n 4` option is used to **specify the number of bytes** to read from the file. In this case, we want to read 4 bytes, which is the size of the `s_log_block_size` field (8 bytes * 4 bits = 32 bits = 4 bytes).
- `superblock.dat` is the name of the file that we want to read.

```bash
$ hexdump -e '"s_log_block_size: " /4 "%d\n"' -s 0x18 -n 4 superblock.dat
s_log_block_size: 2
$ 
```

The output shows that the value of `s_log_block_size` is 2, and this is a *log2* value. We have to `2 ^ (10 + s_log_block_size)` it (according the kernel documention).

```bash
$ bc <<< "2 ^ (10 + 2)"
4096
$ 
```

The block size is 4096 bytes, which is the default block size for most filesystems in Linux, and this is how we can read the superblock and extract information from it.

---

To conclude, the superblock is a very important strucure, it contains a lot of metadata about the filesystem, these infos are used by VFS to manage the filesystem.

## Inode (index node)

“*An inode object represents an object within the filesystem.*”

— [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #The Inode Object](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#id1:~:text=An%20inode%20object%20represents%20an%20object%20within%20the%20filesystem)
<details>
  <summary><code>struct inode_operations</code>:</summary>

```c
struct inode_operations {
        int (*create) (const struct mnt_idmap *, struct inode *,struct dentry *, umode_t);
        struct dentry * (*lookup) (struct inode *,struct dentry *, unsigned int);
        int (*link) (struct dentry *,struct inode *,struct dentry *);
        int (*unlink) (struct inode *,struct dentry *);
        int (*symlink) (const struct mnt_idmap *, struct inode *,struct dentry *,const char *);
        struct dentry *(*mkdir) (const struct mnt_idmap *, struct inode *,struct dentry *,umode_t);
        int (*rmdir) (struct inode *,struct dentry *);
        int (*mknod) (const struct mnt_idmap *, struct inode *,struct dentry *,umode_t,dev_t);
        int (*rename) (const struct mnt_idmap *, struct inode *, struct dentry *,
                       struct inode *, struct dentry *, unsigned int);
        int (*readlink) (struct dentry *, char __user *,int);
        const char *(*get_link) (struct dentry *, struct inode *,
                                 struct delayed_call *);
        int (*permission) (const struct mnt_idmap *, struct inode *, int);
        struct posix_acl * (*get_inode_acl)(struct inode *, int, bool);
        int (*setattr) (const struct mnt_idmap *, struct dentry *, struct iattr *);
        int (*getattr) (const struct mnt_idmap *, const struct path *, struct kstat *, u32, unsigned int);
        ssize_t (*listxattr) (struct dentry *, char *, size_t);
        void (*update_time)(struct inode *inode, enum fs_update_time type,
                            int flags);
        void (*sync_lazytime)(struct inode *inode);
        int (*atomic_open)(struct inode *, struct dentry *, struct file *,
                           unsigned open_flag, umode_t create_mode);
        int (*tmpfile) (const struct mnt_idmap *, struct inode *, struct file *, umode_t);
        struct posix_acl * (*get_acl)(const struct mnt_idmap *, struct dentry *, int);
        int (*set_acl)(const struct mnt_idmap *, struct dentry *, struct posix_acl *, int);
        int (*fileattr_set)(const struct mnt_idmap *idmap,
                            struct dentry *dentry, struct file_kattr *fa);
        int (*fileattr_get)(struct dentry *dentry, struct file_kattr *fa);
        struct offset_ctx *(*get_offset_ctx)(struct inode *inode);
};
```

[`linux/include/linux/fs.h:L2000-L2043`](https://github.com/torvalds/linux/blob/05441d697f7f9a927264f4058cbbc6a03dfcac9d/include/linux/fs.h#L2000-L2043)

</details>

---

An inode is a data structure that represents a file or directory in a *filesystem*. It contains metadata about the file or directory, such as its size, permissions, ownership, timestamps, and pointers to the data blocks that store the actual content of the file or directory. Inodes are used by the *filesystem* to manage files and directories, and they are essential for the operation of the *filesystem*. **Each file or directory in a *filesystem* has a unique inode number**, which is used to identify it within the *filesystem*. The inode number is used by the *filesystem* to locate the inode structure on disk, and to access the metadata and data blocks associated with the file or directory.

Something important to notice: **IT DOES NOT CONTAIN THE FILE NAME**. The file name is stored in the directory entry (dentry) structure, which maps file names to inode numbers. This separation allows for multiple file names (hard links) to point to the same inode, enabling features like hard links and symbolic links. The inode contains all the information about the file or directory, while the dentry provides the mapping between file names and inode numbers.

Something interesting we can do, is to use the `stat` command to display information about a file or directory, including its inode number.

```bash
$ stat random.txt             
  File: random.txt
  Size: 1024        Blocks: 8          IO Block: 4096   regular file
Device: 8,3 Inode: 42          Links: 1
Access: (0644/-rw-r--r--)  Uid: (    0/    root)   Gid: (    0/    root)
Access: 2026-11-02 18:03:19.795975146 +0000
Modify: 2026-11-02 18:03:13.945969853 +0000
Change: 2026-11-05 14:45:49.219645445 +0000
 Birth: 2026-11-02 18:03:13.945969853 +0000
$ 
```

We can see its size, the blocks it occupies, the inode number, the number of links, the permissions, the owner and group, and the timestamps. The inode number is 42 in this case.

At this point, we can say that we have seen only **metadata**, it's something completly hidden from the user, and what is visible are the **filesystem objects**.

Something important to keep in mind: **any object associated to an inode is called a *file***, it's a *rule* (don't know if it's the right term) in native linux filesystems.

Some words about the *hard link*.
A hard link is a directory entry that associates a file name with an inode. When you create a hard link to a file, you are creating an additional directory entry that points to the same inode as the original file. This means that both the original file and the hard link share the same inode number and refer to the same data on disk. If you modify the contents of the file through either the original file or the hard link, the changes will be reflected in both, since they point to the same underlying data. And a hard link cannot be created for directories. **Remember: a hard link point to the inode of a file, not to the file name**.

Here's the list of all the different types of *files*:

- Regular
- Directory
- Block special
- Character special
- Named pipe (FIFO)
- Symbolic link
- Socket

> More info in its man page: [inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html)

---

An *inode* is a data structure that represents a file or directory in a *filesystem*. It contains metadata about the file or directory, such as its size, permissions, ownership, timestamps, and pointers to the data blocks that store the actual content of the file or directory. Inodes are used by the *filesystem* to manage files and directories, and they are essential for the operation of the *filesystem*. **Each file or directory in a *filesystem* has a unique inode number**, which is used to identify it within the *filesystem*. The inode number is used by the *filesystem* to locate the inode structure on disk, and to access the metadata and data blocks associated with the file or directory. And don't forget: **IT DOES NOT CONTAIN THE FILE NAME**. The file name is stored in the directory entry (dentry) structure, which maps file names to inode numbers. This separation allows for multiple file names (hard links) to point to the same inode, enabling features like hard links and symbolic links. The inode contains all the information about the file or directory, while the dentry provides the mapping between file names and inode numbers.

*What is a dentry?*

A dentry (directory entry) is a data structure that represents a single entry in a directory. It contains information about the file or directory that the entry refers to, such as its name, inode number, and other metadata. Dentries are used by the *filesystem* to manage the mapping between file names and inode numbers, and they are essential for the operation of the *filesystem*. Each dentry corresponds to a single file or directory in the *filesystem*, and it is used by the *filesystem* to locate the corresponding inode structure on disk. Dentries are typically stored in memory, and they are used by the *filesystem* to speed up file lookups and other operations.

[`github/linux/include/linux/dcache.h:struct dentry {}`](https://github.com/torvalds/linux/blob/b6a9fa34ce4187cb69d3c588a4bbffc31ce5db8f/include/linux/dcache.h#L93-L143)

![Directory entry (dentry) overview](assets/dentry_overview.png)

> Image from [Tymofii's blog post about building an in-memory filesystem driver from scratch](https://timofey256.github.io/blog/2025/fsys-driver/)

## Directory Entry Cache (dcache)

“*This describes how a filesystem can overload the standard dentry operations. Dentries and the dcache are the domain of the VFS and the individual filesystem implementations. Device drivers have no business here. These methods may be set to NULL, as they are either optional or the VFS uses a default.*”

— [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #Directory Entry Cache (dcache)](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#id1:~:text=This%20describes%20how%20a,default%2E)
<details>
  <summary><code>struct dentry_operations</code>:</summary>

```c
struct dentry_operations {
        int (*d_revalidate)(struct inode *, const struct qstr *,
                            struct dentry *, unsigned int);
        int (*d_weak_revalidate)(struct dentry *, unsigned int);
        int (*d_hash)(const struct dentry *, struct qstr *);
        int (*d_compare)(const struct dentry *,
                         unsigned int, const char *, const struct qstr *);
        int (*d_delete)(const struct dentry *);
        int (*d_init)(struct dentry *);
        void (*d_release)(struct dentry *);
        void (*d_iput)(struct dentry *, struct inode *);
        char *(*d_dname)(struct dentry *, char *, int);
        struct vfsmount *(*d_automount)(struct path *);
        int (*d_manage)(const struct path *, bool);
        struct dentry *(*d_real)(struct dentry *, enum d_real_type type);
        bool (*d_unalias_trylock)(const struct dentry *);
        void (*d_unalias_unlock)(const struct dentry *);
};
```

[`linux/include/linux/dcache.h:L162-L180`](https://github.com/torvalds/linux/blob/05441d697f7f9a927264f4058cbbc6a03dfcac9d/include/linux/dcache.h#L162-L180)

</details>

---

The dentry cache (dcache) is a cache of directory entries (dentries) that is used by the VFS to speed up file system operations. When a file or directory is accessed, the VFS looks up the corresponding dentry in the dcache. If the dentry is found in the cache, the VFS can quickly retrieve the inode and other metadata associated with the file or directory, without having to access the underlying file system on disk. If the dentry is not found in the cache, the VFS will perform a lookup in the underlying file system, and if successful, it will create a new dentry and add it to the dcache for future use.

> At this stage of my research, I think this part is no need to be longer, we should not touch the dcache when we implement our own filesystem driver. REMINDER: change this not depending of how the necessary knowledge is for this chapter.

## The File Object

“*A file object represents a file opened by a process. This is also known as an “open file description” in POSIX parlance.*”

— [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #The File Object](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#id2:~:text=A%20file%20object%20represents%20a%20file%20opened%20by%20a%20process%2E%20This%20is%20also%20known%20as%20an%20%E2%80%9Copen%20file%20description%E2%80%9D%20in%20POSIX%20parlance)
<details>
  <summary><code>struct file_operations</code>:</summary>

```c
struct file_operations {
        struct module *owner;
        fop_flags_t fop_flags;
        loff_t (*llseek) (struct file *, loff_t, int);
        ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
        ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
        ssize_t (*read_iter) (struct kiocb *, struct iov_iter *);
        ssize_t (*write_iter) (struct kiocb *, struct iov_iter *);
        int (*iopoll)(struct kiocb *kiocb, struct io_comp_batch *,
                        unsigned int flags);
        int (*iterate_shared) (struct file *, struct dir_context *);
        __poll_t (*poll) (struct file *, struct poll_table_struct *);
        long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
        long (*compat_ioctl) (struct file *, unsigned int, unsigned long);
        int (*mmap) (struct file *, struct vm_area_struct *);
        int (*open) (struct inode *, struct file *);
        int (*flush) (struct file *, fl_owner_t id);
        int (*release) (struct inode *, struct file *);
        int (*fsync) (struct file *, loff_t, loff_t, int datasync);
        int (*fasync) (int, struct file *, int);
        int (*lock) (struct file *, int, struct file_lock *);
        unsigned long (*get_unmapped_area)(struct file *, unsigned long, unsigned long, unsigned long, unsigned long);
        int (*check_flags)(int);
        int (*flock) (struct file *, int, struct file_lock *);
        ssize_t (*splice_write)(struct pipe_inode_info *, struct file *, loff_t *, size_t, unsigned int);
        ssize_t (*splice_read)(struct file *, loff_t *, struct pipe_inode_info *, size_t, unsigned int);
        void (*splice_eof)(struct file *file);
        int (*setlease)(struct file *, int, struct file_lease **, void **);
        long (*fallocate)(struct file *file, int mode, loff_t offset,
                          loff_t len);
        void (*show_fdinfo)(struct seq_file *m, struct file *f);
#ifndef CONFIG_MMU
        unsigned (*mmap_capabilities)(struct file *);
#endif
        ssize_t (*copy_file_range)(struct file *, loff_t, struct file *,
                        loff_t, size_t, unsigned int);
        loff_t (*remap_file_range)(struct file *file_in, loff_t pos_in,
                                   struct file *file_out, loff_t pos_out,
                                   loff_t len, unsigned int remap_flags);
        int (*fadvise)(struct file *, loff_t, loff_t, int);
        int (*uring_cmd)(struct io_uring_cmd *ioucmd, unsigned int issue_flags);
        int (*uring_cmd_iopoll)(struct io_uring_cmd *, struct io_comp_batch *,
                                unsigned int poll_flags);
        int (*mmap_prepare)(struct vm_area_desc *);
};
```

[`github/linux/include/linux/fs.h:struct file_operations {}`](https://github.com/torvalds/linux/blob/b6a9fa34ce4187cb69d3c588a4bbffc31ce5db8f/include/linux/fs.h#L1923-L1968)

</details>

---




































## Sources

### Official Linux Kernel docs

Virtual File System (VFS):

- Summary that covers **ALL** about *filesystem* in Linux: [Official Linux Kernel documentation - Filesystems in the Linux kernel](https://www.kernel.org/doc/html/latest/filesystems/)
- [Official Linux Kernel documentation - Filesystems in the Linux kernel - Overview of the Linux Virtual File System](https://www.kernel.org/doc/html/latest/filesystems/vfs.html)

The Superblock:

- [Official Linux Kernel documentation - Superblock](https://docs.kernel.org/next/filesystems/ext4/super.html)
- [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #The Superblock Object](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#the-superblock-object)

Index nodes (inodes):

- [Official Linux Kernel documentation - Index Nodes](https://www.kernel.org/doc/html/latest/filesystems/ext4/inodes.html)
- [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #The Inode Object](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#id1)
- [inode(7) — Linux manual page](https://man7.org/linux/man-pages/man7/inode.7.html)

Directory entries cache (dcache):

- [Official Linux Kernel documentation - Overview of the Linux Virtual File System - #Directory Entry Cache (dcache)](https://www.kernel.org/doc/html/latest/filesystems/vfs.html#id3)

### Blog's posts and tutorials

- [Tymofii's blog - building an in-memory filesystem driver from scratch](https://timofey256.github.io/blog/2025/fsys-driver/)
- [Baeldung - What Is Superblock, Inode, Dentry and File in Linux?](https://www.baeldung.com/linux/superblock-inode-dentry-file)
- [Baeldung - Linux Inodes](https://www.baeldung.com/linux/inodes)
- [Linux Handbook - Everything Important You Need to Know About Hard Link in Linux](https://linuxhandbook.com/hard-link/)

### Utilities

- [Baeldung - Creating a Hex Dump of a File](https://www.baeldung.com/linux/create-hex-dump#using-hexdump)
- [Baeldung - Understanding Stale File Handles in Linux](https://www.baeldung.com/linux/stale-file-handles)

### Commands

- [`dd`](https://www.man7.org/linux/man-pages/man1/dd.1.html)
- [`hexdump`](https://man7.org/linux/man-pages/man1/hexdump.1.html)
- [`stat`](https://www.man7.org/linux/man-pages/man2/stat.2.html)
