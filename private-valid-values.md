# private-valid-values

Enabling this rule will result in an error being generated if the value in `private` is not equal to one of the values in the array of valid values.

## Example .npmpackagejsonlintrc configuration

```json
{
  "private-valid-values": [
    false  
  ]
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "bin": true
}
```

### *Correct* example(s)

```json
{
  "bin": false
}
```

## Example .npmpackagejsonlintrc configuration

```json
{
  "private-valid-values": [
    false,
    true
  ]
}
```

## Rule Details

### *Incorrect* example(s)

N/A

### *Correct* example(s)

```json
{
  "bin": false
}
```

```json
{
  "bin": true
}
```