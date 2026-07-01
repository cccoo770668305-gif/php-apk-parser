## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-23 - [Risk of Splat Operator and Native Stream Copying]
**Learning:** Using the splat operator (`...`) with `pack()` or other functions on large arrays (like byte arrays from APKs) can exceed PHP's argument limit (stack size), leading to crashes. Additionally, using native `stream_copy_to_stream` directly on underlying resources bypasses segment/virtual stream abstractions (e.g., in a `Stream` class that only represents a portion of a file), leading to incorrect data copying.
**Action:** Use chunked processing (e.g., 5000-8000 byte/element chunks) for splat operations and prefer buffered chunked loops (`fread` + `fwrite`) for stream copying when segment boundaries must be respected.
