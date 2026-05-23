## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [PHP 8.0+ Compatibility with stream_copy_to_stream]
**Learning:** In PHP 8.0+, passing a negative value (like -1) to the `maxlen` parameter of `stream_copy_to_stream` throws a `ValueError`. Previous versions might have accepted it or behaved differently.
**Action:** When copying the entire remaining stream, omit the `maxlen` parameter or conditionally pass it only if it's greater than 0.

## 2025-02-15 - [Resource Management in Stream::save]
**Learning:** Reassigning a method parameter (like `$destination`) to a new object (e.g., `new Stream(...)`) before checking `is_resource($destination)` makes it impossible to correctly determine if the original input was an external resource that should remain open or an internal one that should be closed.
**Action:** Use local variables to track internally-opened resources and keep the original parameter intact for type checking.
