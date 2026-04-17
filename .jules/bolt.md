## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-04-17 - [Stream Copying and Rewinding]
**Learning:** Using `stream_copy_to_stream` for bulk data transfer between streams is orders of magnitude faster than iterative loops in PHP. However, when copying to a memory stream (`php://memory`) that is returned for immediate use, a manual `rewind()` is necessary as the pointer will be at the end of the stream after the copy.
**Action:** Replace iterative stream copying with `stream_copy_to_stream` and ensure `rewind()` is called on the destination if it's a seekable resource intended for immediate reading.
