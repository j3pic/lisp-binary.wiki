`(read-integer length stream &key (byte-order :little-endian) signed)`

Reads an integer of `length` bytes from the `stream` in the specified `byte-order`.

If `signed` is non-NIL, the number is interpreted as being in two's complement format.

If the `stream` is a `bit-stream`, then the `length` doesn't have to be an integer.

`(write-integer number size stream &key (byte-order :little-endian) signed)`

Writes the `number` of `size` bytes to the `stream`. 
