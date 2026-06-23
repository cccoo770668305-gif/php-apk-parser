## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Inefficient Manual Stream Copying]
**Learning:** Manual byte-by-byte or chunked loops for copying streams in PHP are extremely slow compared to native functions. PHP's `stream_copy_to_stream` is optimized at the C level and significantly reduces function call overhead and context switching.
**Action:** Always prefer `stream_copy_to_stream($source, $dest)` for copying data between resources or saving streams to files.
