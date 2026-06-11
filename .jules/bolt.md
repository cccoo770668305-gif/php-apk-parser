## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Resource Management Bug in Stream::save]
**Learning:** In `Stream::save`, reassigning the destination parameter to a `new Stream()` object broke `is_resource()` checks and led to incorrect resource management, where external handles were being closed. Using local variables for temporary resources is safer and prevents side effects on caller-provided handles.
**Action:** Use local variables for internal resource management and always track whether a resource was opened locally before closing it.
