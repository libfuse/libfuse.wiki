

## General

#### How can I umount a filesystem?

FUSE filesystems can be unmounted either with: 
    
      umount mountpoint
or 
    
      fusermount -u mountpoint

The later does not need root privileges if the filesystem was mounted by the user doing the unmounting. 

#### Why is it called FUSE? There's a ZX Spectrum emulator called Fuse too.

At the time of christening it, the author of FUSE (the filesystem) hadn't heard of [Fuse (the Speccy emulator)](http://fuse-emulator.sourceforge.net/). Which is ironic, since he knew Philip Kendall, the author of that other Fuse from earlier times. Btw. the author of FUSE (the filesystem) also created a Speccy emulator called [Spectemu](http://www.inf.bme.hu/~mszeredi/spectemu/spectemu.html). 

The name wanted to be a clever acronym for _"**F**ilesystem in **USE**rspace"_, but it turned out to be an unfortunate choice. The author has since vowed never to name a project after a common term, not even anything found more than a handful of times on Google. 

#### Is it possible to mount a fuse filesystem from fstab?

Yes, from version 2.4.0 this is possible. The filesystem must adhere to some rules about command line options to be able to work this way. Here's an example of mounting an sshfs filesystem: 
    
    sshfs#user@host:/    /mnt/host    fuse    defaults    0 0
    
The mounting is performed by the `/sbin/mount.fuse` helper script. In this example the FUSE-linked binary must be called _sshfs_ and must reside somewhere in $PATH. 

#### Why don't other users have access to the mounted filesystem?

FUSE imposes this restriction in order to protect other users' processes from wandering into a FUSE filesystem that does nasty things to them such as stalling their system calls forever. 

To lift this restriction for all users or for just root, mount the filesystem with the `-oallow_other` or `-oallow_root` mount option, respectively. Non-root users can only use these mount options if `user_allow_other` is specified in `/etc/fuse.conf`.

[It has been argued](https://bugzilla.gnome.org/show_bug.cgi?id=534284#c4) that allowing users to mount removable media readable by others (as many popular Linux distributions do) presents the same risks and hence there is no point for this FUSE restriction, at least in such distributions. 

## API

#### Which method is called on the close() system call?

`flush()` and possibly `release()`. See the comments in [fuse_lowlevel.h](https://github.com/libfuse/libfuse/blob/master/include/fuse_lowlevel.h)

#### Wouldn't it be simpler if there were a single `close()` method?

No, because the relationship between the `close()` system call and the release of the file (the opposite of open) is not as simple as people tend to imagine. UNIX allows open files to acquire multiple references 

  * after `fork()` two processes refer to the same open file 
  * `dup()` and `dup2()` make another file descriptor refer to the same file 
  * `mmap()` makes a memory mapping refer to an open file 

This means, that for a single `open()` system call, there could be more than one `close()` and possibly `munmap()` calls until the open file is finally released. 

#### Can I return an error from `release()`?

No, it's not possible. If you need to return errors on close, you must do that from `flush()`. 

#### How do I know which is the last `flush()` before `release()`?

You can't. All `flush()` calls should be treated equally. Anyway it wouldn't be worth optimizing away non-final flushes, since it's fairly rare to have multiple write-flush sequences on an open file. The general exception is when a pipe is involved. During pipe construction a pipe a `flush()` will occur right after the file `open()`. This `flush()` may be followed by writes to the file, if any, and then by another `flush()` before the release(). 

#### Why doesn't FUSE forward arbitrary `ioctl()` calls to the filesystem?

Because it's not possible: data passed to `ioctl()` doesn't have a well defined length and structure like `read()` and `write()`. Consider using `getxattr()` and `setxattr()` instead. 

#### Is there a way to know the uid, gid or pid of the process performing the operation?

Yes, use the `fuse_get_context()` function.

#### How should threads be started?

Miscellaneous threads should be started from the `init()` method. Threads started before `fuse_main()` will exit when the process goes into the background. 

#### Is it possible to store a pointer to private data in the fuse_file_info structure?

Yes, the `fh` field is for this purpose. This field may be set in the open() and create() methods, and is available in all other methods having a _struct fuse_file_info_ parameter. Note, that changing the value of 'fh' in any other method as open(), opendir() or create() will have no effect. 

Since the type of 'fh' is _unsigned long_, you need to use casts when storing and retrieving a pointer. Under Linux (and most other architectures) an _unsigned long_ will be able to hold a pointer. 

This could have been done with a union of 'void *' and 'unsigned long' but that would not have been any more type safe as having to use explicit casts. The recommended type safe solution is to write a small inline function that retrieves the pointer from the fuse_file_info structure. 

#### If a filesystem is mounted over a directory, how can I access the old contents?

There are two possibilities:

The first is to set the working directory to DIR after mounting the FUSE
filesystem.  For example before fuse_main() do

     save_dir = open(DIR, O_RDONLY);

And from the init() method do

     fchdir(save_dir);
     close(save_dir);

Then access the files with relative paths.
This method is easy to use but potentially it is unstable and unreliable. It expects the current directory (CWD) of the process to stay the same during filesystem operations. Also this method is GNU/Linux specific (FreeBSD does path resolving in a different way), and it's not even guaranteed to work on future GNU/Linux versions.

The second, more reliable and proper way is to use newer LIBC versions of *at() functions like `fstatat()`, `faccessat()`, `openat()`, `mkdirat()` and etc. These functions are similar to the usual ones but relative path names are interpreted relative to FD - directory descriptor. You can save this descriptor of the original underling (mirrored) directory with old contents in `main()` function before calling `fuse_main()` and hiding the underlying directory:


     DIR * dir = opendir(save_dir_path);
     int save_fd = dirfd(dir);

The saved FD can be stored in `private_data` struct and used as the last argument for `fuse_main()` to be later available in all callback functions by calling `fuse_get_context()->private_data`.

Both these methods do not require root privileges.

## Read-Ahead

Only root can tune read-ahead on linux, using something like
```
at /proc/self/mountinfo 
....
168 22 0:32 / /tmp/test/dest rw,nosuid,nodev,relatime shared:129 - fuse.passthrough_ll passthrough_ll rw,user_id=1003,group_id=1003,allow_other

# sudo sh -c "echo 1024 > /sys/class/bdi/0\:32/read_ahead_kb"

# dd if=/tmp/test/dest/testfile  of=/dev/null bs=1M
```

which then results in

```
setup complete for qid=31
unique: 2, opcode: INIT (26), nodeid: 0, insize: 104, pid: 0
INIT: 7.38
flags=0x73fffffb
max_readahead=0x00020000
   INIT: 7.31
   flags=0x4040f439
   max_readahead=0x00020000
   max_write=0x00100000
   max_background=0
   congestion_threshold=0
   time_gran=1
   unique: 2, success, outsize: 80
unique: 4, opcode: LOOKUP (1), nodeid: 1, insize: 9, pid: 270436
lo_lookup(parent=1, name=testfile)
  1/testfile -> 105965433139232
unique: 6, opcode: OPEN (14), nodeid: 105965433139232, insize: 8, pid: 270436
lo_open(ino=105965433139232, flags=32768)
unique: 8, opcode: FLUSH (25), nodeid: 105965433139232, insize: 24, pid: 270436

--> here:
unique: 10, opcode: READ (15), nodeid: 105965433139232, insize: 40, pid: 270436
lo_read(ino=105965433139232, size=1048576, off=0)


unique: 12, opcode: FLUSH (25), nodeid: 105965433139232, insize: 24, pid: 270436
unique: 14, opcode: RELEASE (18), nodeid: 105965433139232, insize: 24, pid: 0
```