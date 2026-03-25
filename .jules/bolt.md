## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-17 - [High-Performance Stream Copying]
**Learning:** For stream-to-stream data copying (e.g., `Stream::save` or `SeekableStream::toMemoryStream`), using `stream_copy_to_stream()` is orders of magnitude faster than iterative `read()` and `write()` loops. In this codebase, `Stream::save` was taking ~2.2s for 1MB; after switching to `stream_copy_to_stream()`, it takes ~0.015s for 10MB (approx. 1500x speedup). It also correctly handles stream limits and avoids the overhead of intermediate user-land buffers.
**Action:** Replace all iterative stream-to-stream copy loops with `stream_copy_to_stream()`.
