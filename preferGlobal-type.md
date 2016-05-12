# preferGlobal-type

Enabling this rule will result in an error being generated if the value in `preferGlobal` is not a boolean.

## Example .npmpackagejsonlintrc configuration

```json
{
  "preferGlobal-type": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "preferGlobal": 1
}
```

```json
{
  "preferGlobal": ["true"]
}
```

```json
{
  "preferGlobal": "true"
}
```

```json
{
  "preferGlobal": {
    "enabled": "true"
  }
}
```

### *Correct* example(s)

```
{
  "preferGlobal": true
}
```