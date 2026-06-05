## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-06-05 - [Resource Management Anti-Pattern in Stream::save]
**Learning:** In `Stream::save`, reassigning the `$destination` parameter to a `new Stream()` object broke subsequent `is_resource()` checks, causing the code to incorrectly close external resources. This happened because the check was performed on the object wrapper rather than the underlying resource.
**Action:** Use a local boolean flag (e.g., `$opened`) to track internally-opened resources and avoid reassigning parameters that are needed for final state verification.
