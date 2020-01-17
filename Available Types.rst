biztonsag offers several types with different levels of automatic
functionality.

+--------------------+---------------------+----------------------------------+-------------------------------+
|   biztonsag Type   |    Parent Type(s)   |           Header File            |     Helper Creation Macro     |
+====================+=====================+==================================+===============================+
+ :code:`Wrapped`    |       (None)        |  :code:`bitzonsag/wrapped.hpp`   | :code:`BTSHN_MAKE_WRAPPED`    |
+--------------------+---------------------+----------------------------------+-------------------------------+
+ :code:`Comparable` |  :code:`Wrapped`    | :code:`bitzonsag/comparable.hpp` | :code:`BTSHN_MAKE_COMPARABLE` |
+--------------------+---------------------+----------------------------------+-------------------------------+
+ :code:`Orderable`  | :code:`Comparable`  | :code:`bitzonsag/orderable.hpp`  | :code:`BTSHN_MAKE_ORDERABLE`  |
+--------------------+---------------------+----------------------------------+-------------------------------+


:code:`Wrapped`
---------------
A :code:`Wrapped` provides nothing more than a basic wrapping of
whatever the underlying type is.  :code:`operator*` and
:code:`operator->` are provided for access the raw data, with
approprirate overloads for :code:`const` and non-:code:`const`
instances.


:code:`Comparable`
------------------
A :code:`Comparable` provides all the functionality of a
:code:`Wrapped`, plus equality and non-equality via :code:`operator==`
and :code:`operator!=`.  These comparisons are only available when two
:code:`Comparable` objects have the same underlying type and tag type.

:code:`Comparable` is useful to try and avoid boilerplate when working
with things like :code:`std::find`, but can work anywhere so long as


:code:`Orderable`
-----------------
An :code:`Orderable` provides all the functionality of a
:code:`Comparable`, plus overloads for each of the relational
operators: :code:`operator<`, :code:`operator<=`, :code:`operator>`,
and :code:`operator>=`.
