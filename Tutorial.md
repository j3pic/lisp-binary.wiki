# An EXIF Scrubber for JPEG Files.

[Full Source Code](https://github.com/heegaiximephoomeeghahyaiseekh/lisp-binary/blob/master/exif.lisp)

This tutorial is intended to show you how to use LISP-BINARY to build a program to remove EXIF metadata from JPEG files. EXIF metadata can contain various compromising pieces of information, such as the GPS coordinates where the picture was taken, and the make/model of the camera (or phone).

The code shown here actually parses EXIF, so you could adapt it to merely alter the metadata instead of removing it.

Since EXIF data in JPEG files is found in an embedded TIFF file, you will also be writing a TIFF reader/writer.

This tutorial assumes you are already familiar with Common Lisp, and that you already have [Quicklisp](https://www.quicklisp.org/) set up.

# Loading LISP-BINARY

***`CL-USER>`*** `(ql:quickload :lisp-binary)`

