## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2026-03-27 - [Native Stream Copy Optimization]
**Learning:** Native `stream_copy_to_stream` is significantly faster than user-land loops (up to 2700x for 10MB) and handles length limits robustly on non-seekable streams. Manual resource tracking (flagging if opened internally) is necessary to ensure proper `fclose` behavior when a method accepts both paths and resources.
**Action:** Use `stream_copy_to_stream` for all stream-to-stream data transfers.
