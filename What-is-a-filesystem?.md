# We have to start somewhere after all

So let's begin by asking ourselves this simple question, which will naturally lead us to what we'll need to know next: **What is a *filesystem*?**

## Definition

A *filesystem* is a **component of an operating system** or can also be described as a **format and rules** for storing and organizing files on a storage device, such as a hard drive, SSD, USB drive, and anything that can store data.
When we **format a storage device**, we are essentially creating a *filesystem* on it, which will allow the operating system to know how and where to store, read, retrieve, and manage files on that device.
Without a *filesystem* on a storage device, we just have a big block of space where we can store data, but no clue on where to write something properly, where it begins, where it ends, how to not overwrite something else, and most important, the hirarchy of files and directories. Because yes, *filesystem*s also define these concepts of *files* and *directories*, which are the basic building blocks of data organization on a storage device.

>When the concept of *filesystem* was first introduced, they were inspired by office filing cabinets, where each file is stored in a folder, and each folder is stored in a drawer, and each drawer is stored in a cabinet. This is how we fall into the concept of *files* and *directories*.

It is why an external storage device formatted with a PC under *Windows* should not be used on a *Linux* system natively, because it exists a bunch of different *filesystem*s with different rules and specifities or OS compatibility. *Wiundows* uses `NTFS` (*New Technology File System*), while *Linux* essentially uses `ext4` (*Fourth Extended File System*), and *MacOS* uses `APFS` (*APple File System*) (`NTFS` and `APFS` are proprietary *filesystem*s, while `ext4` is open-source). Each of these *filesystem*s has its own rules, structure, are better used for their own OS, and are not compatible with each other.
But we have other *filesystem*s that are compatible with multiple OS, such as *exFAT* (*Extended File Allocation Table*), which is a *filesystem* that can be used on *Windows*, *Linux*, and *MacOS*, and is often used for external storage devices like USB drives and SD cards for a better user experience across different platforms.

If we take `ext4`, this *filesystem* is kernel-based, that means it is implemented in the kernel of *Linux*, so in the **kernel space**. As a simple user of a *Linux* system, the kernel provides an API to letting softwares and tools to interact with the *filesystem* in a user-friendly way **IN** the **user-space**. This is why we can use commands like `ls`, `cd`, `mkdir`, `rm`, and many others to interact with the *filesystem* without having to know how it works under the hood

>This process has an important name in **computing**, it's called: **abstraction**.

---

So, a *filesystem* is the **<u>governor of files organisation and access</u> that organize raw bytes on a storage device**. It is responsible to set the rules of **HOW** files are stored and accessed on a storage device, and provide a way for the operating system to interact with it in a user-friendly way.
If we have to stick a name tag on a *filesystem*, we could say that it is a **<u>kernel featrure</u>**, one of the **MOST** important kernel feature or even a **software** (that's how I understand it, let me know if it's incorrect or a more accurate definition exists).

## High-level disk layout

The next question could be: **How does a *filesystem* organize data on a storage device?** (in *Linux*).

In this section, we'll overview the high-level disk layout of a storage device formatted with a *filesystem* in *Linux*, and how it organizes data on the storage device, later we will go deeper into the details of each notion and concept, (and obviously, near at the end of this wiki, we will implement our own *filesystem* in C).

The high-level disk layout can be represented as follows:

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

This is how 
