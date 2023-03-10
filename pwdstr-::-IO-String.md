## Description

Gets the current working directory and returns it as a string.

## Usage

Takes in no parameters, returns an IO String where its value is the current working directory (Note: `pwdstr` returns an `IO String`, not a `String).

## Example
```
 λ pwdstr
"/home/soundwave"
 λ pwdstr >>= return . reverse
"evawdnuos/emoh/"

```

## Similar Commands
[pwdstr :: IO ()](https://github.com/Archaversine/Haskshell/wiki/pwd-::-IO-()) - Print current working directory.