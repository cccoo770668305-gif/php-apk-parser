## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Broken Resource Management in Stream::save]
**Learning:** In `Stream::save`, the original code reassigned the `$destination` parameter to a `new Stream($resource)` object. This caused subsequent `is_resource($destination)` checks to always fail, leading to the accidental closure of external resources that should have remained open.
**Action:** Use a local variable to track if a resource was opened internally and ensure the original resource handle is used for `is_resource()` checks and native stream operations.
