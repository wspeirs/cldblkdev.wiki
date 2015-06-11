Communication between the nbd-client and the nbd kernel module uses the following protocol:

### Handshake

```
struct old_handshake {
  char nbdmagic[8];           /* "NBDMAGIC" */
  uint64_t version;           /* 0x420281861253, in network byte order */
  uint64_t exportsize;        /* in network byte order */
  uint16_t gflags;            /* global flags, in network byte order */
  uint16_t eflags;            /* per-export flags, in network byte order */
  char zeroes[124];           /* must be sent as zero bytes */
} __attribute__((packed));
```

```
/* Global flags. */
#define NBD_FLAG_FIXED_NEWSTYLE 1

/* Per-export flags. */
#define NBD_FLAG_HAS_FLAGS   1
#define NBD_FLAG_READ_ONLY   2
#define NBD_FLAG_SEND_FLUSH  4
#define NBD_FLAG_SEND_FUA    8
#define NBD_FLAG_ROTATIONAL 16
#define NBD_FLAG_SEND_TRIM  32
```

## Pseudo-code for Kernel & Client

```
nbd = open(nbddev, O_RDWR); // open the device

unsigned long size;
int read_only = (flags & NBD_FLAG_READ_ONLY) ? 1 : 0;

// check to see if the size in 4096 blocks is greater than uint64_t
if (size64>>12 > (uint64_t)~0UL)
    panic("Device too large.\n");

else {
    // set the block size to 4096
    if (ioctl(nbd, NBD_SET_BLKSIZE, 4096UL) < 0)
        panic("Ioctl/1.1a failed: %m\n");

    // compute the size in blocks
    size = (unsigned long)(size64>>12);

    // set the size of the disk in blocks
    if (ioctl(nbd, NBD_SET_SIZE_BLOCKS, size) < 0)
        panic("Ioctl/1.1b failed: %m\n");

    // set the block size
    if (ioctl(nbd, NBD_SET_BLKSIZE, (unsigned long)blocksize) < 0)
        panic("Ioctl/1.1c failed: %m\n");
}

// clear out the socket
ioctl(nbd, NBD_CLEAR_SOCK);

// set the flags
ioctl(nbd, NBD_SET_FLAGS, (unsigned long) flags);

// set the read-only flag
if (ioctl(nbd, BLKROSET, (unsigned long) &read_only) < 0)
    panic("Unable to set read-only attribute for device");

// set the timeout
if (ioctl(nbd, NBD_SET_TIMEOUT, (unsigned long)timeout) < 0)

// set the socket
if (ioctl(nbd, NBD_SET_SOCK, sock) < 0)

// start everything
if (ioctl(nbd, NBD_DO_IT) < 0)
```

### Kernel -> Client -> Server
```
struct request {
  uint32_t magic;               /* 0x25609513 */
  uint32_t type;                /* Request type/command. */
  uint64_t handle;              /* Opaque handle.  */
  uint64_t offset;              /* Request offset. */
  uint32_t count;               /* Request length. */
} __attribute__((packed));
```
```
#define NBD_CMD_READ              0
#define NBD_CMD_WRITE             1
#define NBD_CMD_DISC              2 /* Disconnect. */
#define NBD_CMD_FLUSH             3
#define NBD_CMD_TRIM              4
#define NBD_CMD_MASK_COMMAND 0xffff
#define NBD_CMD_FLAG_FUA    (1<<16)
```

If the kernel is sending a write (`NBD_CMD_WRITE`) request, then `count` bytes must be read from the device. If it is a read request (`NBD_CMD_READ`), then `count` bytes are written to the device during the reply.


### Server -> Client -> Kernel
```
struct reply {
  uint32_t magic;               /* 0x67446698 */
  uint32_t error;               /* 0 = ok, error code */
  uint64_t handle;              /* Opaque handle. */
} __attribute__((packed));
```
