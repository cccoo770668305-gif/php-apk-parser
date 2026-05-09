## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-05-09 - [Inefficient Byte-by-Byte Stream Copying]
**Learning:** Manual `while` loops for stream copying (byte-by-byte or small chunks like 128 bytes) are extremely slow in PHP compared to `stream_copy_to_stream`. Additionally, `SeekableStream::toMemoryStream` was not rewinding the memory stream, leading to unexpected EOF if used immediately. `Stream::save` also had flawed resource management logic that could lead to closing external resources.
**Action:** Use `stream_copy_to_stream` for bulk data transfer between resources. Always `rewind` memory streams after writing if they are intended for immediate reading. Ensure correct resource ownership tracking to avoid closing external handles.
