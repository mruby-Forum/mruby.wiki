## I can't override String#+

```
> class String
* def +
* end
* end
 => nil
> "a" + "b"
 => "ab"
```
This causes a error in CRuby.
This behavior is a limitation by the current implementation.
