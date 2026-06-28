## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Manual Stream Copying and Resource Shadowing]
**Learning:** Manual byte-by-byte loops for copying streams in PHP are extremely slow compared to `stream_copy_to_stream`. Additionally, reassigning method parameters (like `$destination`) can break `is_resource()` checks and lead to incorrect resource management, such as prematurely closing external resource handles.
**Action:** Use `stream_copy_to_stream` for high-performance stream copying. Always use local variables for internal resource tracking to avoid shadowing parameters and ensure external handles are preserved.
