`(read-binary-type '(eval expression) stream &key (byte-order :little-endian) align element-align)`

    (defbinary a-structure ()
        (the-field default-value :type (eval expression)))

The `EVAL` Type Specifier makes it possible to defer the decision of what type a slot will be until the moment it is about to be read (or written). This makes it possible for the type to depend on the values of other slots in the structure, or on anything else you deem necessary. If this type is used as the type of a slot in a `DEFBINARY` struct, then the `expression` will be evaluated in an environment in which all the slots dealt with so far will be bound to variables with the same name. 

If it's used outside of a `DEFBINARY` definition, then the `expression` will be evaluated using `EVAL` in the default environment used by `EVAL`.

The `expression` must evaluate to a type expression, such as `(simple-array (terminated-string 1) 12)`.

This type will then be used to decide how to read the datum. Lisp-Binary accomplishes this by:

1. Generating the code that would have gone into the `READ-BINARY` or `WRITE-BINARY` method at runtime instead of compile time.
2. If in the context of a `DEFBINARY` form, a `LET` form is generated with bindings for all the slots whose values are known, and the generated code is put inside this `LET` form.
3. The resulting code is passed to `EVAL` to perform the actual read or write.
