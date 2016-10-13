    (defmacro define-enum (name size (&key signed (byte-order :little-endian)) &rest values)


Defines an enum type. What this does is allow `LISP-BINARY` to automatically map between
keywords and integer values that are expected to be found in a binary file. The SIZE is in bytes.

Example:

    (define-enum speeds 2
       slow                 ;; Implicitly 0
       light-speed          ;; Implicitly 1
       (ridiculous-speed 5) ;; Explicit value
       ludicrous-speed)     ;; Implicitly 6