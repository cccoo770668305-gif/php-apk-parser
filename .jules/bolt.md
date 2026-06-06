## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-16 - [Native Stream Operations and Resource Management]
**Learning:** Using `stream_copy_to_stream` is orders of magnitude faster than manual loops (up to 400x gain). When a method accepts both a file path and a resource, reassigning the parameter to an object (like `new Stream($res)`) breaks subsequent `is_resource()` checks, leading to incorrect resource closure (e.g. closing external handles).
**Action:** Use native PHP stream functions for bulk operations. Use local boolean flags to track whether a resource was opened internally to ensure correct `fclose()` logic without relying on reassigned parameter checks.
