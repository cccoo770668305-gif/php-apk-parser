## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-15 - [Stream Pointer Management with stream_copy_to_stream]
**Learning:** `stream_copy_to_stream` leaves the destination stream pointer at the end of the copied data. When creating memory streams (like `php://memory`) for immediate consumption by other parts of the application, failing to call `rewind()` or `fseek(0)` will lead to "failed to read" errors or empty results.
**Action:** Always manually reset the stream pointer using `rewind()` or `fseek()` after a bulk write operation if the resource is returned for reading.
