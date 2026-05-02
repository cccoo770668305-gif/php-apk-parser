## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-05-02 - [In-efficient Stream Copying and Resource Management]
**Learning:** Manual iterative loops for stream copying (especially byte-by-byte) are extremely slow in PHP. Additionally, wrapping resources in multiple `Stream` objects can lead to incorrect `is_resource` checks and broken resource management logic (e.g., closing a resource that shouldn't be closed).
**Action:** Use `stream_copy_to_stream` for bulk data movement between streams. It is significantly faster and handles length limits natively. Use a boolean flag to track internally-opened resources instead of relying on re-wrapped object checks.
