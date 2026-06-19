## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Inefficient Manual Stream Copying]
**Learning:** Manual byte-by-byte copying in PHP loops (e.g., in `Stream::save`) is extremely slow compared to the native `\stream_copy_to_stream`. Additionally, reassigning a resource parameter to a wrapper object (like `new Stream($resource)`) breaks subsequent `is_resource()` checks on that variable, leading to incorrect resource management (e.g., closing external handles that should remain open).
**Action:** Always use `\stream_copy_to_stream` for high-performance stream copying and use local variables to track resource status to avoid closing external handles.
