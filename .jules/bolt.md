## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-06-13 - [Stream::save Optimization and Resource Leak]
**Learning:** Using a manual `while(!$this->feof()) { $dest->write($this->read()); }` loop for stream copying is O(n) in PHP user-land and extremely slow (measured ~2s for 1MB). Native `stream_copy_to_stream` is significantly faster (~0.01s for 1MB). Also, reassigning a stream parameter to a new object (e.g., `$destination = new Stream(...)`) breaks `is_resource()` checks on the original variable, leading to incorrect resource management (leaks or premature closes).
**Action:** Always use `stream_copy_to_stream` for bulk data movement between resources and use local variables for internal wrappers to preserve the integrity of parameters.
