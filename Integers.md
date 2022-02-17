`(read-integer length stream &key (byte-order :little-endian) signed (signed-representation :twos-complement))`

Reads an integer of `length` bytes from the `stream` in the specified `byte-order`.

If `signed` is non-NIL, the `:signed-representation` can be either `:twos-complement` (the default)
or `:ones-complement`.

If the `stream` is a `bit-stream`, then the `length` can be a `rational` number (1/8 of a byte = 1 bit).

`(write-integer number size stream &key (byte-order :little-endian) signed (signed-representation :twos-complement))`

Writes the `number` of `size` bytes to the `stream`. 

