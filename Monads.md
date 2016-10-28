#Monads
###Maybe
Maybe Monad implementation consists of *Just* and *Nothing*. If you pass undefined or null to Maybe constructor you get a Nothing object - else you get Just. 
```
Maybe(null).toString()  -> Nothing
Maybe(1).toString()     -> Just
```
####Functions

Just and Nothing have the following functions available

- val - extracts the value out of Maybe  ```Maybe(1).val() -> 1```
- bind - binds the function to Maybe value ```Maybe(1).bind(somefunction)```
- hasValue - Bool - checks if there is a value in Maybe
- toString - prints Just or Nothing

```
