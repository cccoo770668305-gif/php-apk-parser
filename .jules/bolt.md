## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Massive speedup with stream_copy_to_stream]
**Learning:** For stream-to-stream data copying in PHP, `stream_copy_to_stream()` is vastly superior to manual iterative loops (e.g., 2700x faster for 10MB in `Stream::save`). It also allows for cleaner handling of length limits in `SeekableStream::toMemoryStream`.
**Action:** Use `stream_copy_to_stream()` whenever data needs to be moved between streams without modification. Always be careful with variable shadowing/reassignment (like in the original `Stream::save`) that can break resource management logic.
