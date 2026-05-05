## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Inefficient Stream Copying]
**Learning:** Using a manual `while (!$this->feof()) { $dest->write($this->read()); }` loop in PHP for copying streams is extremely slow for large files. Additionally, reassigning a resource parameter to a wrapper object before checking `is_resource()` can break resource management logic.
**Action:** Use `stream_copy_to_stream($src, $dest)` for high-performance stream copying. Always track internal resource opening with a separate boolean flag (e.g. `$opened`) to ensure external resources are not accidentally closed.
