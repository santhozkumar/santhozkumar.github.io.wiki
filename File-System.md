## Inode 

## Journaling

A journaling file system is a file system that keeps track of changes not yet committed to the
file system's main part by recording the goal of such changes in a data structure
known as a "journal", which is usually a circular log. In the event of a system
crash or power failure, such file systems can be brought back online more quickly
with a lower likelihood of becoming corrupted.  After a crash, recovery simply
involves reading the journal from the file system and replaying changes from this
journal until the file system is consistent again.

journal implementations (such as the JBD2 layer in ext4) bracket every change
logged with a checksum, on the understanding that a crash would leave a partially
written change with a missing (or mismatched) checksum that can simply be ignored
when replaying the journal at next remount.

### Physical Journal
A physical journal logs an advance copy of every block that will later be written to the main file system.
If there is a crash when the main file system is being written to, the write can simply be
replayed to completion when the file system is next mounted. impose a significant
performance penalty because every changed block must be committed twice to storage,
but may be acceptable when absolute fault protection is required

### Logical Journal
A logical journal stores only changes to file metadata in the journal, and trades
fault tolerance for substantially better write performance.[9

For example, appending to a file may involve three separate writes to:

1. The file's inode, to note in the file's metadata that its size has increased.
2. The free space map, to mark out an allocation of space for the to-be-appended data.
3. The newly allocated space, to actually write the appended data.  

In a metadata-only journal, step 3 would not be logged. If step 3 was not done, but steps 1 and 2 are replayed during recovery, the file will be appended with garbage.


### XFS 
- XFS is built for large file reads and writes (e.g media files)
- XFS can perform read and write operations in parallel

The XFS file system scales to exabytes of data storage without affecting performance
and it will store files up to 500TB

### Ext4
- use case is business systems that require advanced security. 
- does not have the parallel I/O that XFS uses
- choose ext4 when needed extended directory and file system security 
- The ext4 file system is faster when you have limited CPU bandwidth and work with smaller files


After the drive has been partitioned wiht one FS, to repartion it again with other FS, it needs to wiped of all the data


Both XFS and ext4 support a system called journaling



## /proc filesystem
https://en.wikipedia.org/wiki/Procfs



## Overlay FS

An overlay-filesystem tries to present a filesystem which is the result over overlaying
one filesystem on top of the other.

