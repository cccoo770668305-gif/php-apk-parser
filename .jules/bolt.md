## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [High-Performance Stream Copying]
**Learning:** Manual byte-by-byte or small-chunk loops for copying streams in PHP are extremely slow. `stream_copy_to_stream` is a native C implementation that is significantly faster (measured ~500x speedup for 10MB). Additionally, reassigning a resource handle variable to an object (e.g., `new Stream($resource)`) inside a method breaks subsequent `is_resource()` checks on that variable, leading to resource management bugs.
**Action:** Use `stream_copy_to_stream` for all stream-to-stream data transfers. Track whether a resource was opened locally versus passed from outside to ensure `fclose()` is only called on locally opened resources.
