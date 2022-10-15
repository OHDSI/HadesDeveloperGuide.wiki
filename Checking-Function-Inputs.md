## Using Checkmate 

At the start of your functions, developers should check all inputs of the function using {checkmate}. 

```
#Good
hadesFunction <- function(inputA, inputB) {

  checkmate::assert_character(inputA)
  checkmate::assert_numeric(inputB)
  
  
  # your fancy code
}

```