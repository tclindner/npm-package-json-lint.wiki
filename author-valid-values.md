# private-valid-values

Enabling this rule will result in an error being generated if the value in `author` is not equal to one of the values in the array of valid values.

## Example .npmpackagejsonlintrc configuration

```json
{
  "author-valid-values": [
    "Thomas",
    "Thomas Lindner"  
  ]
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