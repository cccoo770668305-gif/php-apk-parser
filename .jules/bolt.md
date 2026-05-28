## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-14 - [Resource Management in Stream::save]
**Learning:** Reassigning a parameter that holds a resource (like `$destination`) to a new object wrapping that resource can make it difficult to later determine if the original resource was opened internally or passed as an external handle. This lead to a bug where external handles were being closed prematurely.
**Action:** Use a local variable (e.g., `$opened`) to track the provenance of a resource before wrapping it in an object, ensuring that only internally-opened resources are closed upon completion.
