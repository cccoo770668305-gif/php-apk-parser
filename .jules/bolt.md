## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-04-09 - [Massive Speedup with stream_copy_to_stream]
**Learning:** Replacing iterative `read`/`write` loops with PHP's native `stream_copy_to_stream` for file saving yielded a ~2000x speedup for 10MB files. Additionally, the original implementation had a bug where it tried to close externally provided resources because of a faulty `is_resource` check on an object wrapper.
**Action:** Always prefer `stream_copy_to_stream` for data transfer between streams and explicitly track if a resource was opened internally before calling `fclose`.
