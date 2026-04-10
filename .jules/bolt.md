## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Inefficient Stream Saving and Resource Leak]
**Learning:** Using iterative `fread`/`fwrite` loops to copy streams is extremely slow in PHP compared to `stream_copy_to_stream()`. Additionally, the original `Stream::save` implementation had a resource leak where it re-wrapped the destination in a `new Stream` object, causing it to lose track of whether it should close the underlying resource.
**Action:** Use `stream_copy_to_stream()` for bulk data movement between streams. Always track if a resource was opened locally (e.g., via a boolean flag) to determine if it should be closed, rather than relying on object state that might be overwritten.
