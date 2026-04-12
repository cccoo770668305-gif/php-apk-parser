## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Manual Stream Copying Overhead]
**Learning:** Manual chunked reading loops in PHP (e.g., `while (!feof) { fread(128); ... }`) are significantly slower than native stream functions due to function call overhead and buffer management. `stream_copy_to_stream` can achieve an 8x+ speedup by handling the copy at the C level.
**Action:** Use `stream_copy_to_stream()` for any stream-to-stream data transfer. Remember to call `rewind()` on the destination stream if it needs to be read immediately after copying.
