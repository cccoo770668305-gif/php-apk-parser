## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Stream::save Optimization & Bug Fix]
**Learning:** Reassigning a resource parameter (e.g., $destination) to an object in PHP breaks subsequent `is_resource()` checks, leading to logic errors in resource management (like closing external handles). Additionally, native `stream_copy_to_stream` is ~1400x faster than a manual byte-by-byte loop in PHP.
**Action:** Use local variables for internal resource management and always prefer native stream functions for data transfer.
