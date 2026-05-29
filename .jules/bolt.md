## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-05-29 - [Broken Resource Management in Stream::save]
**Learning:** Reassigning a parameter to a new object (e.g., `$destination = new Stream(...)`) before performing an `is_resource()` check on it will always result in `false`, because an object is not a resource. This caused `Stream::save` to incorrectly call `close()` on external resources it didn't open.
**Action:** Always use a local variable to track if a resource was opened internally, and perform type checks before reassigning variables.
