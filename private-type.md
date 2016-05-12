# private-type

Enabling this rule will result in an error being generated if the value in `private` is not either a boolean.

## Example .npmpackagejsonlintrc configuration

```json
{
  "private-type": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "private": 1
}
```

```json
{
  "private": ["true"]
}
```

```json
{
  "private": "true"
}
```

```json
{
  "private": {
    "enabled": "true"
  }
}
```

### *Correct* example(s)

```
{
  "private": true
}
```