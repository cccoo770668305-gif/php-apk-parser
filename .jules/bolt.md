## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Resource Management Bug in Stream::save]
**Learning:** In `Stream::save`, reassigning the `$destination` parameter to a `new Stream()` object (which is a wrapper) causes `is_resource($destination)` to return `false` in later checks, even if it was originally a resource. This leads to logic errors in resource management, such as incorrectly closing (or failing to close) handles. Additionally, native `stream_copy_to_stream` is orders of magnitude faster than a manual byte-by-byte loop in PHP.
**Action:** Use local variables for internal resource management to avoid parameter reassignment side effects. Prefer native stream functions for bulk data transfer.
