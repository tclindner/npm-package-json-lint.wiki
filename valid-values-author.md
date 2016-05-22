# valid-values-author

Enabling this rule will result in an error being generated if the value in `author` is not equal to one of the values in the array of valid values.

## Example .npmpackagejsonlintrc configuration

```json
{
  "valid-values-author": ['error', [
    "Thomas",
    "Thomas Lindner"  
  ]]
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "author": "Lindner"
}
```

### *Correct* example(s)

```json
{
  "author": "Thomas"
}
```

```json
{
  "author": "Thomas Lindner"
}
```

## History

* Introduced in version 0.1.0
* Renamed from author-required to require-author in version 1.0.0