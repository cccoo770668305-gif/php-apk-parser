## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Efficient Stream Copying]
**Learning:** In PHP, copying data between streams using an iterative `while(!feof) { fwrite(fread()) }` loop is significantly slower than using the native `stream_copy_to_stream()` function. This is especially true when reading small chunks (like 128 bytes in `SeekableStream::toMemoryStream`), as each iteration incurs function call overhead. `stream_copy_to_stream()` is implemented in C and uses much larger internal buffers.
**Action:** Use `stream_copy_to_stream()` for high-throughput stream-to-stream data transfer. It also correctly handles copying a specific number of bytes via the `$maxlength` parameter without the risk of over-reading from non-seekable streams.
