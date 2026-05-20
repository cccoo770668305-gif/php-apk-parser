## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-20 - [Inefficient Stream Copying]
**Learning:** Manual character-by-character loops for stream copying (`while (!$this->feof()) { $this->read() }`) are extremely slow in PHP. Additionally, wrapping a resource in a class and then checking `is_resource()` on the object instance is a logic error that leads to incorrect resource management (e.g., closing handles that shouldn't be closed).
**Action:** Use `\stream_copy_to_stream()` for high-throughput stream copying and use an explicit boolean flag to track internally opened resources.
