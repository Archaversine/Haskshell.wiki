## Description

An alias for `setCurrentDirectory`, sets the current working directory to a specified directory.

## Usage

The function takes in one argument of type `FilePath` that is the path to set the current directory to. Note that `up` can be used as a substitute for `".."` (e.g. `cd up` instead of `cd ".."`). 

## Examples

```
 λ pwd
/home/soundwave/Documents
 λ cd "HIST104"
 λ pwd
/home/soundwave/Documents/HIST104
 λ cd up
 λ pwd
/home/soundwave/Documents
```

## Similar Commands