## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Inadvertent Resource Closure in Stream Utilities]
**Learning:** In `Stream::save`, reassigning a method parameter (the destination) and then wrapping it in a new object caused `is_resource()` to fail on subsequent checks. This led to the code incorrectly calling `close()` on resources that were passed in from outside, which the caller might have expected to remain open.
**Action:** Use local variables for internal resource management and verify the resource state *before* any object wrapping or reassignment. Always respect the caller's ownership of passed-in resources.
