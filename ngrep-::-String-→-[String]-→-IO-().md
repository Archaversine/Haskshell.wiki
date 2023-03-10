## Description

Searches through a list of strings that **do not** have a specified infix. Prints the results to the terminal.

## Usage

The function takes in two arguments, one that is of type `String` that is the infix to use, and a list of strings that is the list of strings to search through. The function returns nothing as results are printed via `putStrLn`.

## Examples

```
 λ ngrep "hi" ["this", "that", "hi", "thin"]
that
```

```
 λ lsstr >>= ngrep "org"
WritingAssignment4
```

## Similar Commands