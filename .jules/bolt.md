## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [High-Throughput Stream Copying]
**Learning:** Manual `while (!$stream->feof()) { $dest->write($stream->read()); }` loops in PHP are extremely slow for large data because of the high overhead of repeated user-land function calls.
**Action:** Use `\stream_copy_to_stream($src, $dest)` for high-performance stream copying. This is implemented in C and can be thousands of times faster for large files.
