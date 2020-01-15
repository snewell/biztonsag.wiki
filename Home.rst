biztonsag is a header-only C++ (14+) library providing type-safety where
otherwise ubiquitous types would be used.  biztonsag is designed to be
simple to use with minimal effort and have no runtime overhead;
:code:`static_assert` is used to verify no additional memory overhead,
and current results from Compiler Explorer show identical assembly
(other than changes in name-mangling).

Consider the following code:

.. code:: C++

    int rectangle_area(int width, int height) {
        return width * height;
    }

    void foo(int width, int height) {
        std::cout << "The area is "
                  << rectangle_area(width,
                                    width) // <-- BUG!  Should pass height!
                  << '\n';
    }

While obvious here, this type of bug can be hard to spot in complex
code, and automated quality tools like unit tests and linters often
struggle to understand the necessary semantics.  The equivalent code
with biztonsag would look this like:


.. code:: C++

    BTSHN_MAKE_WRAPPED(int, Width);
    BTSHN_MAKE_WRAPPED(int, Height);
    BTSHN_MAKE_WRAPPED(int, Area);

    Area rectangle_area(Width width, Height height) {
        return Area{(*width) * (*height)};
    }

    void foo(Width width, Height height) {
        std::cout << "The area is "
                  << *(rectangle_area(width,
                                      width)) // <-- Compilation error;
                                              //     no conversion from
                                              //     Width to Height
                  << '\n';
    }
