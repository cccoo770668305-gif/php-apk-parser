## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Native Stream Operations Performance]
**Learning:** Manual user-land loops for copying streams in PHP (e.g., in `Stream::save`) are highly inefficient. `stream_copy_to_stream` is significantly faster (~20x in this codebase) and more memory-efficient as it's implemented in the PHP core.
**Action:** Use native PHP functions like `stream_copy_to_stream` for bulk data transfer between resources.

## 2025-02-15 - [Resource Management Bug in Save]
**Learning:** Reassigning a parameter that holds a resource (or an expected resource) to a new object (like `new Stream()`) can break logic that depends on `is_resource()` checks later in the method. It also led to incorrectly closing external resource handles.
**Action:** Use local variables for internal resource management and avoid reassigning method parameters that are intended to be checked for their original type.
