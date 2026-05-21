## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Broken Resource Management in Stream::save]
**Learning:** In `Stream::save`, reassigning the `$destination` parameter to a `new Stream()` object broke subsequent `is_resource()` checks because an object is not a resource. This caused the method to always call `close()` on the destination, even if it was an externally provided resource that should have been left open.
**Action:** Use a boolean flag (e.g., `$opened`) to track if a resource was created internally. Only close resources that were opened within the method. Use `\stream_copy_to_stream` for high-performance data transfer between resources.
