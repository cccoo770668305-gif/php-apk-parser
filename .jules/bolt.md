## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Inefficient Stream-to-Stream Copying]
**Learning:** Using an iterative byte-by-byte loop to copy data between streams in PHP is extremely slow and memory-intensive due to high function call overhead. Additionally, reassigning a resource variable to an object wrapper and then performing `is_resource()` checks on that variable can lead to logic errors in resource management (e.g., failing to close a handle or incorrectly attempting to close one that shouldn't be touched).
**Action:** Use `\stream_copy_to_stream()` for high-performance data transfer between resources. Track whether a resource was opened internally using a boolean flag to ensure correct cleanup logic.
