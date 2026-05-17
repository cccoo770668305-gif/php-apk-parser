## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Stream Copying Performance and Resource Management]
**Learning:** Using native `stream_copy_to_stream` is orders of magnitude faster than manual loops in PHP. In `Stream::save`, I discovered a bug where reassigning a resource parameter to a wrapper object broke `is_resource()` checks, leading to incorrect resource management (closing external handles).
**Action:** Use `stream_copy_to_stream` for bulk data transfer. Track resource ownership with a dedicated boolean flag instead of relying on `is_resource()` after potential variable reassignment.
