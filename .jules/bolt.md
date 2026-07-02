## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Parameter Reassignment Breaks Resource Safety]
**Learning:** In `Stream::save`, reassigning the `$destination` parameter to a `new Stream()` object caused `is_resource($destination)` to always return false later, leading to the incorrect closing of external resources. Additionally, copying streams byte-by-byte in user-land is extremely slow (~165x slower than 8KB chunks for 1MB).
**Action:** Use local variables for destination resources to preserve the original parameter's type for safety checks. Always use buffered chunked loops (8KB+) or native `stream_copy_to_stream` for efficient I/O.
