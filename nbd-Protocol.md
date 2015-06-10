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
