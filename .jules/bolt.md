## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-17 - [Inefficient Stream Copying and Resource Mismanagement]
**Learning:** Manual byte-by-byte copying in `Stream::save` was extremely slow (~1.78s per 1MB). Additionally, wrapping the destination resource in a new `Stream` object and then checking `is_resource()` on that object would always fail, causing external handles to be incorrectly closed.
**Action:** Use native `\stream_copy_to_stream` for maximum efficiency. Always use local variables for destination resources and track whether they were opened locally (by path) or provided externally (as handles) to ensure safe resource cleanup.
