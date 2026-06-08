## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-16 - [Extreme Speedup with stream_copy_to_stream]
**Learning:** Manual loops for copying streams in PHP are highly inefficient. Replacing an iterative byte-by-byte loop in `Stream::save` with `\stream_copy_to_stream` resulted in a ~300x performance gain (from ~2.1s to ~0.007s per MB). Also, reassigning parameters that hold resources (like `$destination = new Stream(...)`) can break `is_resource()` checks and lead to incorrect resource management (e.g., closing external handles).
**Action:** Use `\stream_copy_to_stream` for bulk I/O operations between resources. Use a local boolean flag (e.g., `$opened`) to track if a resource was created internally to safely decide whether to call `fclose()`.
