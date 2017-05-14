# Monads
### Maybe
Maybe Monad implementation consists of *Just* and *Nothing*. If you pass undefined or null to Maybe constructor you get a Nothing object - else you get Just. 
```
F.Maybe(null).toString()  -> Nothing
F.Maybe(1).toString()     -> Just
```
#### Properties

Just and Nothing have the following properties

- #### val

  extracts the value out of Maybe  
  ```
  F.Maybe(1).val() -> 1
  ```

- #### bind

  binds the function to Maybe value

  ```
  function add1(x){return x + 1}
  F.Maybe(1).bind(add1).val() -> 2
  ```
  You can also bind multiple functions
  ```
  F.Maybe(1)
    .bind(add1)
    .bind(otherfunction)
    .bind(thirdfunction)
    .val()
  ```
  and combine bind and maybe
  ```
  F.Maybe('flib)
   .bind(toUpper)
   .maybe('No name', F.id) -> FLIB

  ```

- #### maybe

  first argument is default value and second is the function.
  You can assign default value in case you get a nothing and you can provide
  additional functions to operate on value or just Identity function that spits out the same value.

  ```
  F.Maybe(null).maybe('No name',F.id); -> returns No name
  F.Maybe('flib').maybe('No name',F.id); -> returns flib
  F.Maybe(1).maybe('No value',add1); -> returns 2
  ```

- #### hasValue
  Bool - checks if there is a value in Maybe
  ```
  F.Maybe(1).hasValue() -> true
  F.Maybe(null).hasValue() -> false
  ```

- #### toString
  prints Just or Nothing
  ```
  F.Maybe(1).toString() -> Just
  F.maybe(null).toString -> Nothing
  ```

