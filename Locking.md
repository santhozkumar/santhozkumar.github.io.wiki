### Exclusive and shared locs
https://www.linkedin.com/advice/3/what-some-common-locking-scenarios-patterns-different#:~:text=systems%2C%20such%20as%3A-,1%20Shared%20and%20exclusive%20locks,from%20reading%20or%20modifying%20it.  


### Advisory and Mandatory Locking

https://www.thegeekstuff.com/2012/04/linux-file-locking-types/
https://kernel.org/doc/Documentation/filesystems/mandatory-locking.txt/


## File Locking

File locks are applied using the flock() and fcntl() system calls
(and the lockf() library routine which is a wrapper around fcntl().) 