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