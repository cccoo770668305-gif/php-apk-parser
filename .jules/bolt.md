## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Native Stream Copying vs. Manual Loops]
**Learning:** Manual byte-by-byte or small-chunk loops for copying streams in PHP are extremely slow and error-prone. In this codebase, `Stream::save` was taking ~2s for 1MB due to a manual loop. Additionally, reassigning destination parameters to new objects can break resource management logic (e.g., `is_resource` checks).
**Action:** Use `\stream_copy_to_stream` for efficient data transfer between resources. It leverages native C implementation, is significantly faster (~1400x in this case), and avoids logic errors associated with manual pointer management and boundary conditions. Always use local variables for destination resources to preserve the integrity of passed-in handles.
