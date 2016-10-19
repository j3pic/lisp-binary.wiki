# An EXIF Scrubber for JPEG Files.

[Full Source Code](https://github.com/heegaiximephoomeeghahyaiseekh/lisp-binary/blob/master/exif.lisp)

This tutorial is intended to show you how to use LISP-BINARY to build a program to remove EXIF metadata from JPEG files. EXIF metadata can contain various compromising pieces of information, such as the GPS coordinates where the picture was taken, and the make/model of the camera (or phone).

The code shown here actually parses EXIF, so you could adapt it to merely alter the metadata instead of removing it.

Since EXIF data in JPEG files is found in an embedded TIFF file, you will also be writing a TIFF reader/writer.

This tutorial assumes you are already familiar with Common Lisp, and that you already have [Quicklisp](https://www.quicklisp.org/), EMACS, and SLIME set up.

# Setting up the REPL

At the REPL prompt:

***`CL-USER>`*** `(ql:quickload :lisp-binary)`

Then, create a package for the project in the source buffer (exif.lisp):

    (defpackage :exif
         (:use :common-lisp :lisp-binary :lisp-binary-utils))
    (in-package :exif)

Finally, command the REPL to go into the new package:

***`CL-USER>`*** `(in-package :exif)`

***`EXIF>`***

# A minimal JPEG reader

To get at the EXIF data, you don't need to implement the whole [JPEG specification](https://www.w3.org/Graphics/JPEG/jfif3.pdf). All you
need is to get the first few "segments", as they call them, until you get to the one
with the EXIF data. Then you can read the rest of the file as just a byte array.

Each segment of a JPEG file begins with a tag that identifies what kind of segment it is.
The segment has the following format:

First, two octets for the magic number and the code:

    FF cc
    
Then, depending on the value of *cc*, an integer of either 16 bits or 32 bits, or nothing at all. If it's a 16-bit integer, it's the *length*, otherwise it's something called the *restart interval*. This can be represented in Lisp-Binary as follows:

    ;; NOT THE FINAL IMPLEMENTATION
    (defbinary jpeg-generic-tag (:byte-order :big-endian)
      (magic #xff :type (magic :actual-type (unsigned-byte 8)
                               :value #xff))
      (code 0 :type (unsigned-byte 8))
      (length-or-restart-interval
              0 :type (eval
                       (case code
                         (#xdd '(unsigned-byte 32))
                         ((#xd8 #xd0 #xd1 #xd2 #xd3 #xd4 #xd5 #xd6 #xd7
                                #xd9)
                          'null)
                         (otherwise
                          '(unsigned-byte 16))))))

This generates a `(defstruct jpeg-generic-tag ...)` form, along with implementations of the methods `READ-BINARY` and `WRITE-BINARY`. These methods read or write their struct sequentially, in this case starting with the `magic` field.

The `magic` field uses the `magic` type:

    (magic :actual-type (unsigned-byte 8)
           :value #xff)

What that does is tell Lisp-Binary to read an `(unsigned-byte 8)` (eg, an octet) and raise a condition
of type `LISP-BINARY:BAD-MAGIC-VALUE` if the value is not `equal` to FF hex (255 decimal). In the event that this condition is raised, the restart `CONTINUE` will be defined so that you can ignore it, although I've found that when this exception gets thrown, it's a sign that the file isn't being read correctly.

The `code` field is just an uninteresting byte, and then we have the `length-or-restart-interval` field. For its `:type`, it has what looks like an `eval` statement, but if you look carefully, you'll see that the argument is not quoted. 

The `eval` here is not the Lisp function `eval`, but the EVAL Type Specifier. The expression given as an argument will be evaluated every time a `jpeg-generic-tag` is read, and must create the name of the type that needs to be read. After the type is determined, then `READ-BINARY` will read that type, and `WRITE-BINARY` will write it. In this particular case,
we check if the `code` indicates that this tag falls into one of three categories:

1. The tag requires the 32-bit *restart interval* instead of a 16-bit length
2. The tag has no trailing integer at all (ie, has a `NULL` type).
3. The tag has a 16-bit length.

The `NULL` type is special. It indicates that the field is to be skipped entirely. It is neither read nor
written, and the corresponding member variable is set to NIL when `READ-BINARY` creates it.

It would be nice if we could separate the `length` field from the `restart-interval` tag. The `NULL` type makes this possible:

    ;; STILL NOT THE FINAL IMPLEMENTATION
    (defbinary jpeg-generic-tag (:byte-order :big-endian)
      (magic #xff :type (magic :actual-type (unsigned-byte 8)
                               :value #xff))
      (code 0 :type (unsigned-byte 8))
      (length 0 :type (eval
                       (case code
                         ((#xd8 #xd0 #xd1 #xd2 #xd3 #xd4 #xd5 #xd6 #xd7
                                #xd9 #xdd)
                          'null)
                         (otherwise
                          '(unsigned-byte 16)))))
      (restart-interval nil :type (eval
                                   (if (= code #xdd)
                                       '(unsigned-byte 32)
                                       'null))))

Finally, it would be useful to know how many bytes into the file the tag and the
`length` field appear. The location of the tag is useful mainly for debugging purposes,
but we need the location of the `length` field to be able to correctly write the JPEG
file back to disk.

The `FILE-POSITION` type is another special type that doesn't read or write anything to/from disk. Instead, the reader/writer takes the current file position using `CL:FILE-POSITION` and puts it into the member variable. A `FILE-POSITION` field acts like an invisible tag.

    ;; Final implementation. You can copy and paste this.

    (defbinary jpeg-generic-tag (:byte-order :big-endian)
      (offset 0 :type file-position)
      (magic #xff :type (magic :actual-type (unsigned-byte 8)
                               :value #xff))
      (code 0 :type (unsigned-byte 8))
      (length-offset 0 :type file-position)
      (length 0 :type (eval
                       (case code
                         ((#xd8 #xd0 #xd1 #xd2 #xd3 #xd4 #xd5 #xd6 #xd7
                                #xd9 #xdd)
                          'null)
                         (otherwise
                          '(unsigned-byte 16)))))
      (restart-interval nil :type (eval
                                   (if (= code #xdd)
                                       '(unsigned-byte 32)
                                       'null))))

## Reading a JPEG Segment

The simplest possible way to describe a JPEG segment is as follows:

    ;; NOT THE FINAL IMPLEMENTATION
    (defbinary jpeg-generic-segment (:byte-order :big-endian)
      (tag nil :type jpeg-generic-tag)
      (contents nil :type (eval
                           (cond ((null (slot-value tag 'length))
                                  'null)
                                 (t `(simple-array (unsigned-byte 8) (,(- (slot-value tag 'length) 2))))))))

The above first reads a `jpeg-generic-tag` (defined above), then it either reads
the contents or it doesn't depending on whether the tag's `length` field was `NIL`.

You can try it at the REPL: 

***`EXIF>`*** `(defparameter *stream* (open-binary #P"/path/to/some-jpeg-file.jpg"))`

    *STREAM*

***`EXIF>`*** `(read-binary 'jpeg-generic-segment *stream*)`

    #S(JPEG-GENERIC-SEGMENT
       :TAG #S(JPEG-GENERIC-TAG
               :OFFSET 0
               :MAGIC 255
               :CODE 216
               :LENGTH-OFFSET 2
               :LENGTH NIL
               :RESTART-INTERVAL NIL)
       :CONTENTS NIL)
    2
***`EXIF>`*** `(file-position *stream* 0)` *;; Go back to the beginning*

Calling `read-binary` repeatedly will give you each successive segment in the file, until you get to a certain point, and then you'll get a `BAD-MAGIC-VALUE` error. 

The `CODE` value above indicates which segment contains the EXIF data. It will be one of the segments that has a `CODE` of 225, which indicates a JPEG "APP1" segment.

We'll need to parse this segment, but any other segment can just be read as a bunch of bytes, since we don't care
what's in them.

## Reading the "APP1" segment

    (defvar *exif-header* #x457869660000)

    (defbinary jpeg-app1-body (:byte-order :big-endian)
      (exif-header 0 :type (unsigned-byte 48))
      (body nil :type (eval (if (= exif-header *exif-header*)
                                'tiff
                                'null))))


    (defbinary jpeg-generic-segment (:byte-order :big-endian)
      (file-position 0 :type file-position)
      (tag nil :type jpeg-generic-tag)
      (contents nil :type (eval
                           (cond ((= (slot-value tag 'code) 225)
                                  'jpeg-app1-body)
                                 ((null (slot-value tag 'length))
                                  'null)
                                 (t `(simple-array (unsigned-byte 8) (,(- (slot-value tag 'length) 2)))))))
      (buffer nil :type (eval
                         (if (or (and (jpeg-app1-body-p contents)
                                      (tiff-p (slot-value contents 'body)))
                                 (jpeg-tag-no-length-p tag))
                             'null
                             `(simple-array (unsigned-byte 8) (,(- (slot-value tag 'length) 8))))))
      (file-positioner nil :type (custom :reader
                                         (lambda (stream)
                                           (values
                                            (and (not (jpeg-tag-no-length-p tag))
                                                 (file-position stream
                                                                (+ (slot-value tag 'length-offset)
                                                                   (slot-value tag 'length))))
                                            0))
                                         :writer
                                         (lambda (obj stream)
                                           (declare (ignore obj))
                                             (if (jpeg-tag-no-length-p tag)
                                                 (let ((end-position (file-position stream)))
                                                   (with-file-position ((slot-value tag 'length-offset) stream)
                                                     (write-integer (- end-position (slot-value tag 'length-offset))
                                                                    2 stream :byte-order :big-endian)))
                                               0)))))
