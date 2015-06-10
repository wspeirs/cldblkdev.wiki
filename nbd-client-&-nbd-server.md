nbd (Network Block Device) is a device that serves blocks from a remote machine.

## nbd-server
The server component is where the actual blocks for the device reside. It serves these blocks to the nbd-client.

## nbd-client
The client connects to the `nbd` kernel module which creates a block device. The nbd-client provides the nbd device a socket so that block read/write requests can be made.