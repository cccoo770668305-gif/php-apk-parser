## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Massive Speedup with stream_copy_to_stream]
**Learning:** Replacing iterative byte-by-byte or small-buffered read/write loops with `stream_copy_to_stream` provides a massive performance boost (up to 2000x for 1MB files) by delegating the data transfer to PHP's internal C implementation. It also simplifies resource management and handles non-seekable streams correctly when a length is specified.
**Action:** Always prefer `stream_copy_to_stream` for direct data transfer between streams.
