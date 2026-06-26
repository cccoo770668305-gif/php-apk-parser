## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Stream Resource Management and Native Copying]
**Learning:** In `Stream::save`, reassigning the `$destination` parameter to a `new Stream()` object broke the subsequent `is_resource()` check, causing external resources to be incorrectly closed. Additionally, manual byte-by-byte copying loops in PHP are extremely slow compared to native functions.
**Action:** Use native `stream_copy_to_stream` for efficient data transfer and use local variables for destination resources to ensure external handles remain open and are managed correctly.
