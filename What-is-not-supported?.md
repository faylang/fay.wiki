This list is probably incomplete, if there is no test case and no open issue, please create one!


## Basic GHC types

We don't feel it's necessary to support things like `Int64` or unboxed tuples. Fay's number types are represented as JS numbers for simplicity. This is a pragmatic choice. Changing it would also dramatically change the scope of Fay.


## Threads

JavaScript is single threaded, we keep Fay that way to stay close to the actual runtime.


## Type classes

Declarations of type class methods are ignored. You can still use type classes to enforce constraints such as:
```
data JQuery
class Selectable
instance Selectable Element
instance Selectable Text
select :: Selectable a => Automatic a -> Fay JQuery
```

We plan to support type classes at least partially in the short term.


## Package imports

Package imports are ignored. These are used internally by fay-base.

No plans to support this, but let us know if you have a use case for it!

