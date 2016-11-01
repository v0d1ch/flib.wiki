#Functions

##compose
You can compose two or more functions together. They will be evaluated from right to left.
```
  function mult2(x){return x * 2;}
  function add1(x){return x + 1;}
  var composition = F.compose(add1, mult2);
  composition(2) -> 5
```