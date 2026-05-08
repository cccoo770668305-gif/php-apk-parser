## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-08 - [Broken Resource Ownership in Stream::save]
**Learning:** Reassigning a resource parameter to a `new Stream()` wrapper inside a method (like `Stream::save`) breaks `is_resource()` checks on that variable, making it impossible to correctly determine if the resource was opened internally or passed from outside. This leads to incorrect `fclose()` calls or missing ones.
**Action:** Use a boolean flag (e.g., `$opened`) to track if a resource was created locally, and interact with resource handles directly for low-level operations like `stream_copy_to_stream`.
