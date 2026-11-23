# We have to start somewhere after all

So let's begin by asking ourselves this simple question, which will naturally lead us to what we'll need to know next: **What is a *filesystem*?**

## Definition

A *filesystem* is a **component of an operating system** or can also be described as a **format and rules** for storing and organizing files on a storage device, such as a hard drive, SSD, USB drive, and anything that can store data.
When we **format a storage device**, we are essentially creating a *filesystem* on it, which will allow the operating system to know how and where to store, read, retrieve, and manage files on that device.
Without a *filesystem* on a storage device, we just have a big block of space where we can store data, but no clue on where to write something properly, where it begins, where it ends, how to not overwrite something else, and most important, the hirarchy of files and directories. Because yes, *filesystem*s also define these concepts of *files* and *directories*, which are the basic building blocks of data organization on a storage device.
>When the concept of *filesystem* was first introduced, they were inspired by office filing cabinets, where each file is stored in a folder, and each folder is stored in a drawer, and each drawer is stored in a cabinet. This is how we fall into the concept of *files* and *directories*.

It is why an external storage device formatted with a PC under *Windows* should not be used on a *Linux* system natively, because it exists a bunch of different *filesystem*s with different rules and specifities or OS compatibility. *Windows* uses `NTFS` (*New Technology File System*), while *Linux* essentially uses `ext4` (*Fourth Extended File System*), and *MacOS* uses `APFS` (*APple File System*) (`NTFS` and `APFS` are proprietary *filesystem*s, while `ext4` is open-source). Each of these *filesystem*s has its own rules, structure, are better used for their own OS, and are not compatible with each other.
But we have other *filesystem*s that are compatible with multiple OS, such as *exFAT* (*Extended File Allocation Table*), which is a *filesystem* that can be used on *Windows*, *Linux*, and *MacOS*, and is often used for external storage devices like USB drives and SD cards for a better user experience across different platforms.

If we take `ext4`, this *filesystem* is kernel-based, that means it is implemented in the kernel of *Linux*, so in the **kernel space**. As a simple user of a *Linux* system, the kernel provides an API to letting softwares and tools to interact with the *filesystem* in a user-friendly way **IN** the **user-space**. This is why we can use commands like `ls`, `cd`, `mkdir`, `rm`, and many others to interact with the *filesystem* without having to know how it works under the hood
>This process has an important name in **computing**, it's called: **abstraction**.

---

So, a *filesystem* is the **<u>governor of files organisation and access</u> that organize raw bytes on a storage device**. It is responsible to set the rules of **HOW** files are stored and accessed on a storage device, and provide a way for the operating system to interact with it in a user-friendly way.
If we have to stick a name tag on a *filesystem*, we could say that it is a **<u>kernel featrure</u>**, one of the **MOST** important kernel feature or even a **software** (that's how I understand it, let me know if it's incorrect or a more accurate definition exists).

## High-level disk layout

The next question could be: **How does a *filesystem* organize data on a storage device?** (in *Linux*).

In this section, we'll overview the high-level disk layout of a storage device formatted with a *filesystem* in *Linux*, and how it organizes data on the storage device, later we will go deeper into the details of each notion and concept, (and obviously, near at the end of this wiki, we will implement our own *filesystem* in C).

This is how it can be represented if you look how a brand new unformatted storage device:

```txt
+----------------------------------------------------+
|                                                    |
|                                                    |
|                                                    |
|                                                    |
|                                                    |
|                                                    |
|                     Raw bytes                      |
|                                                    |
|                                                    |
|                                                    |
|                                                    |
|                                                    |
|                                                    |
+----------------------------------------------------+
```

And the high-level disk layout can be represented as follows after a storage device is formatted with a *filesystem*:

```txt
+---------+---------------+--------------------------+
| Group 0 | Block 0       | Superblock               |
|         | Block 1       | Block Group Descriptor   |
|         |       …       | Data Block Bitmap        |
|         |       …       | Inode Bitmap             |
|         |       …       | Inode Table              |
|         |       …       |                          |
|         |       …       | Data Blocks              |
|         | Block 32767   |                          |
|---------+---------------+--------------------------+
| Group 1 |       …       |                          |
|         |       …       | Data Blocks              |
|         | Block 65535   |                          |
+---------+---------------+--------------------------+
|    …    |       …       |                          |
+---------+---------------+--------------------------+
| Group16 | Block 524288  | Data Block Bitmap        |
|         |       …       | Inode Bitmap             |
|         |       …       | Inode Table              |
|         |       …       |                          |
|         |       …       | Data Blocks              |
|         | Block 1048576 |                          |
+---------+---------------+--------------------------+
```

We can notice that the disk is divided into **group blocks**, each group block contains **blocks**, and each block contains **several types of data**.
And these data can be naturally user data (files and directories), or metadata like the ***superblock*** which is contains information about the *filesystem* itself. The **`block group descriptor`** which contains information about the block group, the **`data block bitmap`** which is a bitmap that indicates which data blocks are free or used, the **`inode bitmap`** which is a bitmap that indicates which inodes are free or used, and the **`inode table`** which contains information about files and directories (inodes).
>This list is not exhaustive, and we will go deeper into the details of each notion and concept later in this wiki.

## Vocabulary

We can also note some important definitions for keeping in mind for later:

- **Block**: storage space unit. Is a group of sectors. Blocks are in turn grouped into larger units called **block groups**.
- **Block group**: larger storage space unit that can contain several blocks. Each block group contains a certain type of data. For example, the *Group 0* always contains the *superblock* (a special block that we will see later), other block group are called **Group Descriptors**, other **Data Block Bitmaps**, and more. We can have several same type of block group, for example, we can have several **Data Block Bitmaps** block groups, but only one *Group 0* with a *superblock*.
- **Block Group Descriptor**: contains information about the block group, such as the number of free blocks, the number of free inodes, and the location of the **inode table**.
- **Data Block Bitmap**: tracks the usage of data blocks in a block group.
- **Inode Bitmap**: records which entries in the **inode table** are free or used.
- **Inode Table**: each block **group descriptor** points to the start of the table. Stores metadata about files and directories, such as their size, permissions, the location of their data blocks and more.
- **Hard link**: a reference to a file's inode, allowing multiple directory entries to point to the same file.
- **Soft link (symbolic link)**: a special type of file that points to another file or directory by its path, rather than its inode.

These definitions are not exhaustive, and we will go deeper into the details of each notion and concept later in this wiki. A *filesystem* is a complex system, so let's take it step by step.

## Sources

### Official Linux Kernel docs

- [Official Linux Kernel documentation - Blocks](https://origin.kernel.org/doc/html/next/filesystems/ext4/blocks.html)
- [Official Linux Kernel documentation - Block Groups](https://origin.kernel.org/doc/html/next/filesystems/ext4/blockgroup.html)
- [Official Linux Kernel documentation - Super blocks](https://origin.kernel.org/doc/html/next/filesystems/ext4/super.html)
- [Official Linux Kernel documentation - Index Nodes](https://kernel.org/doc/html/latest/filesystems/ext4/inodes.html)
- [Official Linux Kernel documentation - Block and inode Bitmaps](https://origin.kernel.org/doc/html/next/filesystems/ext4/bitmaps.html)

### Tutorials and blog post

- [Baeldung - What Is Superblock, Inode, Dentry and File in Linux?](https://www.baeldung.com/linux/superblock-inode-dentry-file)
- [Tymofii's blog - building an in-memory filesystem driver from scratch](https://timofey256.github.io/blog/2025/fsys-driver/)
- [Dev.to - Farhad Rahimi Klie - How to Build Your Own Filesystem From Scratch in C](https://dev.to/farhadrahimiklie/how-to-build-your-own-filesystem-from-scratch-in-c-2b7f)

### Generic documentation

- [Wikipedia - File system](https://en.wikipedia.org/wiki/File_system)
- [Wikipedia - Superblock (file system)](https://en.wikipedia.org/wiki/Superblock_(file_system))
- [Wikipedia - Abstraction layer](https://en.wikipedia.org/wiki/Abstraction_layer)

---

With this introduction, we know what a *filesystem* is, how it work at a high level. The next step is to understand the **Virtual File System (VFS)**, an important concept in *Linux* to understand for implementing a *filesystem*.
