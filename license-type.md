# license-type

Enabling this rule will result in an error being generated if the value in `license` is not a string.

## Example .npmpackagejsonlintrc configuration

```json
{
  "license-type": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "license": 1
}
```

```json
{
  "license": ["MIT"]
}
```

```json
{
  "license": {
    "code": "MIT"
  }
}
```

### *Correct* example(s)

```json
{
  "license": "MIT"
}
```