## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Resource Management and Stream Pointers]
**Learning:** In `Stream::save`, the original code reassigned the `$destination` parameter to a new object, which broke `is_resource()` checks and led to closing external handles. Also, when copying to a memory stream using `stream_copy_to_stream`, the pointer is left at the end, so `rewind()` is necessary if the resource is returned for immediate use.
**Action:** Use local variables or flags to track internally-opened resources for proper `fclose()`. Always `rewind()` a newly populated memory stream before returning it.
