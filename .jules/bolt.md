## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-05-22 - [Native Stream Copying]
**Learning:** Manual byte-by-byte loops for saving/copying streams in PHP (e.g. `while (!$s->feof()) { $d->write($s->read()); }`) are extremely slow due to massive function call overhead. For a 1MB file, this can take over 1.7 seconds. Additionally, wrapping destination resources in class instances within such loops can mask resource management bugs (e.g., closing external handles).
**Action:** Use `\stream_copy_to_stream($source, $dest)` for high-performance stream I/O. It's implemented in C and is orders of magnitude faster. Always track internally opened resources with a flag to avoid incorrectly closing external handles.
