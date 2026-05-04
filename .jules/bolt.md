## 2025-02-15 - [Inefficient Byte Array Conversion]
**Learning:** Reading a binary stream one byte at a time using `fread(1)` in a loop is extremely slow in PHP due to function call overhead. Additionally, the original implementation had a bug where `while (!$this->feof())` combined with `readByte()` would append an extra `0` byte at the end of every stream, because `feof()` only becomes true *after* a failed read.
**Action:** Always prefer bulk reading with `stream_get_contents` or `fread($h, $size)` and converting to an array with `unpack('C*', $data)` when a byte array is needed. This is faster and avoids the trailing zero bug.

## 2025-05-15 - [Iterative Stream Copying Bottleneck]
**Learning:** Manual `while(!feof)` loops with `fread`/`fwrite` for copying streams (seen in `Stream::save` and `SeekableStream::toMemoryStream`) are extremely slow (~970x slower for 10MB) and prone to resource management bugs. Specifically, reassigning a resource to a wrapper object before checking `is_resource()` broke logic intended to prevent closing external handles.
**Action:** Use `stream_copy_to_stream()` for all stream-to-stream operations. It is implemented in C, handles buffers efficiently, and supports a `$maxlength` parameter. Always `rewind()` the destination stream if it's a new `php://memory` resource being returned for consumption.
