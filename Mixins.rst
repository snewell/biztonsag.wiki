Often you'll want to use operators in a way similar to the following:

.. code:: C++

    BTSHN_MAKE_WRAPPED(Width, int);
    // ...
    Width w{10};
    auto w2 = w * 2; // ERROR
    auto w3 = w + Width{20}; // ERROR

biztonsag supports these operations, but requires you explicitly add every
combination of types that you need to operate on, *including the result* (see
the _`Explicit Nature` section for an explanation).  The above example would
work by using the "mixin" macros:

.. code:: C++

    BTSHN_MAKE_WRAPPED(Width, int);
    namespace btshn {
        BTSHN_MAKE_PLUS(Width, Width, Width);
        BTSHN_MAKE_TIMES(Width, int, Width);
    }
    // ...
    Width w{10};
    auto w2 = w * 2; // Width w2{*w * 2}
    auto w3 = w + Width{20}; // Width w3{*w + 20}

If the left-hand operand and result are the same type (as in both cases here),
the assignment version of the operator will work as well.

.. code:: C++

    BTSHN_MAKE_WRAPPED(Width, int);
    namespace btshn {
        BTSHN_MAKE_PLUS(Width, int, Width);
        BTSHN_MAKE_TIMES(Width, int, Width);
    }
    // ...
    Width w{10};
    w += 15; // w = 25
    w *= 3; // w = 75


Available Mixins
----------------
The following mixins are provided.

+-------------------------------+----------------------------+-----------------------------------+
|        Helper Macro           |         Operators          |           Header File             |
+===============================+============================+===================================+
+ :code:`BTSHN_MAKE_BITAND`     | :code:`&` and :code:`&=`   |  :code:`biztonsag/bitop.hpp`      |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_BITOR`      | :code:`|` and :code:`|=`   |  :code:`biztonsag/bitop.hpp`      |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_DIVIDES`    | :code:`/` and :code:`/=`   |  :code:`biztonsag/arithmetic.hpp` |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_LEFTSHIFT`  | :code:`<<` and :code:`<<=` |  :code:`biztonsag/bitop.hpp`      |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_MINUS`      | :code:`-` and :code:`-=`   |  :code:`biztonsag/arithmetic.hpp` |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_PLUS`       | :code:`+` and :code:`+=`   |  :code:`biztonsag/arithmetic.hpp` |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_RIGHTSHIFT` | :code:`>>` and :code:`>>=` |  :code:`biztonsag/bitop.hpp`      |
+-------------------------------+----------------------------+-----------------------------------+
+ :code:`BTSHN_MAKE_TIMES`      | :code:`*` and :code:`*=`   |  :code:`biztonsag/arithmetic.hpp` |
+-------------------------------+----------------------------+-----------------------------------+

Each macro takes three arguments:

1. The left-hand operand.  This type *must* be a biztonsag type.
2. The right-hand operand.  This can be any type provided the actual operator
   arguments will compile.  If the second argument is a biztonsag type, it will
   automatically be dereferenced when the operator is invoked.
3. The result type.  This can be any type that the actual operator overlod's
   result can convert to.

If the left-hand and result types are the same, the assignment version of the
operator will be provided as well.  The result of these operator calls will
always be a reference to the left-hand operand in order to match standard
behavior.


Explicit Nature
---------------
Implicitly adding support for operators has several problems:

Raw Types
~~~~~~~~~
In some cases, supporting operations with the underlying raw type makes sense:

.. code:: C++

     BTSHN_MAKE_WRAPPED(Width, int);
     // ...
     Width w{10};
     w += 5; // Passes the sniff test

Most people would probably agree that it's no problem to add an :code:`int` to
a :code:`Width`, but consider a scenario where the type represents a primary
key in a database:

.. code:: C++

     BTSHN_MAKE_WRAPPED(Id, int);
     // ...
     Id key{0};
     key += 10; // What does this mean?


Wrapped Types
~~~~~~~~~~~~~

.. code:: C++

     BTSHN_MAKE_WRAPPED(Year, int);
     // ...
     Year current{2019};
     auto another = current + current; // What does adding two Years mean?


Result Types Aren't Obvious
~~~~~~~~~~~~~~~~~~~~~~~~~~~
In code like the following, the result of operations is obvious.

.. code:: C++

     BTSHN_MAKE_WRAPPED(UnixTime, int); // Seconds since 01-Jan-1970 00:00:00
     BTSHN_MAKE_WRAPPED(Seconds, int);
     // ...
     UnixTime epoch{0};
     Seconds half_day{60 * 60 * 12}; // 12 hours if my math is right
     UnixTime lunch_time = epoch + half_day; // Noon, let's eat

Unfortunately, we can't say the same about code like this:

.. code:: C++

     full_day + epoch; // What's the result?

The only types that biztonsag can implicilty know about in the previous example
are :code:`UnixTime` and :code:`Seconds`, neither of which is a logical result
of the operation (to the average person anyway).
