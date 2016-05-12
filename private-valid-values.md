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
  "private": true
}
```

### *Correct* example(s)

```json
{
  "private": false
}
```

## Example .npmpackagejsonlintrc configuration

```json
{
  "private": [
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
  "private": false
}
```

```json
{
  "private": true
}
```