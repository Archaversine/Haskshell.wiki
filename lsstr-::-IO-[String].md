## Description

The `lsstr` function find's all directories and files in the current working directory, and returns them as a list of strings. This is helpful for when the results of `ls` are needed for a calculation.

## Usage

The function takes in no arguments, and returns a list of strings.

## Examples

```
 λ lsstr
["WritingAssignment4","FinalPaper.org","Readings.org"]
 λ lsstr >>= filterM (\x -> return $ last x == 'g')
["FinalPaper.org","Readings.org"]
```

## Similar Commands