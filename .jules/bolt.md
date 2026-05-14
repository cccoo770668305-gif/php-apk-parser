## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-16 - [Inefficient Stream Copying and Resource Management]
**Learning:** Manual chunk-based loops for stream copying (e.g., using `fread`/`fwrite`) are slow in PHP compared to `stream_copy_to_stream`. Additionally, re-wrapping resources into new objects (like `new Stream($resource)`) can break `is_resource()` checks used for cleanup logic, leading to accidental resource closure or leaks.
**Action:** Use `\stream_copy_to_stream` for high-performance data transfer between resources. When a method accepts both a path and a resource, use a boolean flag (e.g., `$opened = true`) to track if the resource was created internally and needs to be closed.
