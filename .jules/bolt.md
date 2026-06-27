## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Inefficient Stream Copying and Resource Leak]
**Learning:** Manual byte-by-byte copying between streams in PHP (`while (!$s->feof()) { $d->write($s->read()); }`) is extremely slow compared to native `\stream_copy_to_stream`. Additionally, reassigning parameters that are objects/resources can lead to confusing state and incorrect `is_resource()` checks, causing resources to be closed prematurely or leaked.
**Action:** Use `\stream_copy_to_stream()` for efficient stream transfers. Use local variables for tracking whether a resource was opened internally to ensure proper cleanup without affecting external resources.
