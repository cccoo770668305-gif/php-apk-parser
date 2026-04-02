## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Native Stream Copying]
**Learning:** For stream-to-stream data copying in PHP, native `stream_copy_to_stream()` is vastly superior to iterative `read()`/`write()` loops. In this codebase, `Stream::save` showed a ~2000x speedup (1.77s to 0.0008s for 1MB) after switching to the native function. Additionally, `SeekableStream::toMemoryStream` was significantly improved by replacing a 128-byte buffered loop with a native copy.
**Action:** Always use `stream_copy_to_stream()` for high-throughput stream copying. It reduces function call overhead and leverages internal C-level optimizations.
