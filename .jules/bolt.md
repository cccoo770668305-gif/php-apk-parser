## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Manual Stream Copying and Resource Management Bug]
**Learning:** Manual byte-by-byte copying between streams in PHP is orders of magnitude slower than native `\stream_copy_to_stream`. Additionally, reassigning a resource parameter to an object (e.g., `$destination = new Stream(...)`) within a method breaks subsequent `is_resource()` checks on that parameter, leading to logic errors in resource lifecycle management (e.g., closing external handles that should remain open).
**Action:** Use native stream functions for bulk operations and use local variables when wrapping resources to preserve the integrity of the original parameters for lifecycle checks.
