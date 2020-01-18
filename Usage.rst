biztonsag offers several :code:`class`\es depending on your needs.  For
the sake of simplicity, this page will assume that you're using the
simplest type, :code:`Wrapped`, which provides only the type-safety.

Automatic Method
----------------
This method should be fine for just about any scenario.  If you have
special cases), you can use the `Manual Method`_ that's described below.

.. code:: C++

    #include <biztonsag/wrapped.hpp>

    BTSHN_MAKE_WRAPPED(Foo, int);

That's it.  You'll have a type called :code:`Foo` that's backed by an
:code:`int`.  You can access the underlying value with either
:code:`operator*` or :code:`operator->`, similar to iterator types.


Under The Hood
~~~~~~~~~~~~~~
:code:`BTSHN_MAKE_WRAPPED` is a macro that will:

1. Create a an empty :code:`struct` in a (probably) unique
   :code:`namespace`: :code:`detail::auto_btshn`.  While the
   :code:`namespace`'s name shouldn't be depended on, it's unlikely to
   change.
2. Create a type alias via :code:`using` to a
   :code:`btshn::Wrapped<YOUR_TYPE, AUTOTAG>`.  The alias will be
   created in whatever scope the macro is run in.


Manual Method
-------------
.. code:: C++

    #include <biztonsag/wrapped.hpp>

    struct FooTag { };
    using Foo = ::btshn::Wrapped<int, FooTag>;

This would be useful if you wanted to use :code:`FooTag` for something
else (e.g., some type of generic code that's specialized on the tag
object).  Please be aware that having a unique tag per type is how
implicit conversions are eliminated, so reusing tag types may reduce
any benefits biztonsag provides.
