## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-05-12 - [Incorrect Resource Management in Stream Wrappers]
**Learning:** Reassigning a resource parameter to a class wrapper (e.g., `new Stream($resource)`) before checking `is_resource()` breaks logic intended to track if the resource was provided by the caller or opened internally. In `Stream::save`, this led to always closing the resource, even if it belonged to the caller.
**Action:** Use a separate flag (e.g., `$opened = true`) and keep the raw resource in a variable for `is_resource` checks and final `fclose` calls to ensure caller-owned resources are not accidentally closed.
