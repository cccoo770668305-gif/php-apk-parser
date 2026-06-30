## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Inefficient Stream Copying and Resource Management]
**Learning:** Manual iterative copying in `Stream::save` (reading and writing one byte at a time in PHP) is extremely slow (~2s for 1MB). Additionally, reassigning the destination parameter to a new `Stream` object broke `is_resource` checks, causing external handles to be closed incorrectly.
**Action:** Use native `stream_copy_to_stream` for bulk data transfers between streams. Always use local variables for internal resource management to avoid breaking checks on external handles.
