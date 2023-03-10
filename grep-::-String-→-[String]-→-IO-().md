## Description

Searches a list of strings for specified matching infix and prints the results to the terminal.

## Usage

The function takes in two arguments, one of type `String` that is the infix to search for, and a list of strings to search through. The function returns nothing and prints the results to the terminal via `putStrLn`.

## Examples

```
 λ grep "hi" ["this", "that", "hi", "thin"]
this
hi
thin
```


```
 λ ls
(D rw-) WritingAssignment4
(F rw-) FinalPaper.org
(F rw-) Readings.org
 λ lsstr >>= grep "org"
FinalPaper.org
Readings.org
```

## Similar Commands