## Description

List all the files in the current working directory as a color coded list. Shows files in the format `(X rwx) NAME` where `X` is a white F if the item is a file and a blue D if the item is a directory (the name of the item will also share the same color). `r`, `w`, and `x` correspond to the read, write, and execute permissions of the item. If an item lacks a specific permission: a `-` will show up in its place.

## Usage

This function takes in zero arguments, and returns nothing. Results are printed via `putStrLn`.

## Example
```
 λ ls
(D rw-) WritingAssignment4
(F rw-) FinalPaper.org
(F rw-) Readings.org
```

## Similar Commands