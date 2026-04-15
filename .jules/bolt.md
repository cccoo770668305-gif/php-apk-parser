## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-02-16 - [Inefficient Iterative Stream Copying]
**Learning:** Manual iterative loops for stream copying (reading/writing 1 byte or 128 byte chunks) are extremely slow in PHP. Using `stream_copy_to_stream` is implemented in C and can provide a 1000x speedup for large transfers. Additionally, it handles non-seekable streams correctly by reading exactly the requested length, which avoids errors when trying to seek back on a network or pipe stream.
**Action:** Replace iterative `fread`/`fwrite` loops with `stream_copy_to_stream` for any stream-to-stream data transfer. Always `rewind()` the destination stream if it is a memory resource that will be read immediately after.
