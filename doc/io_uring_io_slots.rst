io_uring I/O Slots
==================

``register_ioslots=1`` enables Jens Axboe's experimental ``io_uring`` I/O slot
interface for the ``io_uring`` engine.

What fio registers
------------------

fio creates one slot for each ``(io_u buffer, target file)`` pair. Each slot is
built from:

* one fixed buffer entry from fio's registered buffer table
* one fixed file entry from fio's registered file table

After registration, fio submits reads and writes with
``IORING_OP_SLOT_RW``. Each SQE carries:

* the slot id in ``sqe->buf_index``
* the device offset in ``sqe->off``
* the per-buffer offset in ``sqe->addr``
* the I/O size in ``sqe->len``
* direction in ``sqe->rw_flags``

When to use it
--------------

Use I/O slots when all of the following are true:

* the job uses ``ioengine=io_uring``
* the target is a raw block device or partition
* ``direct=1``
* ``fixedbufs=1``
* ``registerfiles=1``
* the kernel includes Jens's ``io_uring`` I/O slot series

This path is meant for repeated direct block I/O where submission-side CPU cost
matters more than API generality.

Restrictions
------------

fio rejects ``register_ioslots=1`` with:

* regular files or other non-block-device targets
* ``io_uring_cmd``
* buffered I/O
* metadata buffers (``md_per_io_size``)
* ``nowait=1``
* ``uncached=1``
* atomic writes

The kernel still enforces block-layer constraints such as valid alignment,
supported device topology, and the requirement that the target not be a stacking
device such as ``dm`` or ``md``.

Example
-------

::

	[slot-read]
	ioengine=io_uring
	filename=/dev/nvme0n1
	direct=1
	rw=randread
	bs=4k
	iodepth=64
	fixedbufs=1
	registerfiles=1
	register_ioslots=1
	hipri=1

Standalone test tool
--------------------

``t/io_uring`` gained a matching toggle:

::

	t/io_uring -I1 -B1 -F1 -p1 -d128 -c32 -s32 /dev/nvme0n1

The test tool registers one shared fixed buffer and then one slot per file. Each
request selects its slice of the shared buffer by passing a buffer offset in the
slot SQE.
