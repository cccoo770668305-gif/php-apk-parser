## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Stream Optimization & Resource Bug]
**Learning:** Utility methods that wrap resources in objects should avoid reassigning the parameter variable if they need to check its original type later. In `Stream::save`, reassigning `$destination` caused external resources to be incorrectly closed. Performance-wise, `stream_copy_to_stream` is roughly 300x faster than a byte-by-byte PHP loop for 1MB operations.
**Action:** Use local variables to track whether a resource was opened internally. Always prefer `stream_copy_to_stream` for I/O operations and use at least an 8KB buffer for partial reads to minimize function call overhead.
