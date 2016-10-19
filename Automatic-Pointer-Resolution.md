*Type signature:*
* `(POINTER &key pointer-type data-type base-pointer-name region-tag)`

Specifies that the value is really a pointer to another value somewhere else
in the file. When reading, if a `BASE-POINTER-NAME` is supplied and a base-pointer
tag has been created, then the pointer will be treated as an offset from that
base-pointer. If no `BASE-POINTER-NAME` is provided, then the pointer is treated
as being an absolute file-position.
    
The `:POINTER-TYPE` key specifies the type of the pointer itself, and must be some kind
of integer.
    
The `:DATA-TYPE` specifies the data that is being pointed to.
    
The `:REGION-TAG` is used when writing. When `WRITE-BINARY` writes this field, what
it really does is just write a zero pointer (since the object being pointed to
proably occurs later in the file, so we don't know what the address is going to
be yet). Then `WRITE-BINARY` stores the address *OF THE POINTER*, along with a
serialized representation  of the data to be written.  
    
When any `WRITE-BINARY` method gets to a `REGION-TAG` field, it writes out all the data
that has been stored under that tag's name, and goes back to update the pointers.
    
`POINTERs` cannot be automatically written if they point to an earlier part of the file
than they themselves occur (no backwards-pointing pointers)
    
Because it must go back and change what it has previously written, the stream must
be opened with `:DIRECTION :IO.`
    
All I/O involving `POINTER`s, `REGION-TAG`s, or `BASE-POINTER`s should be performed
within a `WITH-LOCAL-POINTER-RESOLVING-CONTEXT` block.
    
Example:
    
                   (defbinary bar ()
                     (pointer-1 nil :type (pointer :pointer-type (unsigned-byte 16)
                                                   :data-type  (terminated-string 1)
                                                   :base-pointer-name foo-base
                                                   :region-tag foo-region))
                     (pointer-2 0   :type (pointer :pointer-type (unsigned-byte 16)
                                                   :data-type quadruple-float
                                                   :base-pointer-name foo-base
                                                   :region-tag foo-region)))
    
                   (defbinary foo ()
                     (foo-base 0 :type base-pointer)
                     (bar nil :type bar)
                     ;; POINTER-1 and POINTER-2 will point to this:
                     (foo-region nil :type (region-tag :base-pointer-name foo-base)))
                                                        
    
                   (with-local-pointer-resolving-context
                       (let ((input (with-open-binary-file (in "foo.bin")
                                       (read-binary 'foo in))))
                          (with-open-binary-file (out "bar.bin"
                                                  :direction :io)
                              (write-binary input stream))))

# BASE-POINTER

* `BASE-POINTER`
    
Instead of reading or writing this field, `CL:FILE-POSITION` will be called
on the current stream, and the address returned will be stored under a tag
with the same name as this slot. The tag can then be used to calculate
file positions and offsets. See the `POINTER` type for an example.

* `FILE-POSITION`
    
Like `BASE-POINTER`, but no global tag is stored. The slot will contain the
address in the file of the next thing to be read. No actual reading or
writing is triggered by a slot of this type.

# REGION-TAG
            
* `(REGION-TAG &key base-pointer-name)`
    
Instead of writing the value of this slot, all `POINTER`s that have the same
`REGION-TAG` name as this slot will be written out here, and the corresponding
offsets will be updated. The file being written must be opened with
`:DIRECTION :IO`. The `POINTER`s themselves will be written as offsets from
whatever object has the `BASE-POINTER` named `BASE-POINTER-NAME`.
    
