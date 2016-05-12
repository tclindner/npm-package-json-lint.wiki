# config-type

Enabling this rule will result in an error being generated if the value in `config` is not an object.

## Example .npmpackagejsonlintrc configuration

```json
{
  "config-type": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "config": 8080
}
```

```json
{
  "config": ["port", "8080"]
}
```

```json
{
  "config": "port: 8080"
}
```

### *Correct* example(s)

```json
{
  "config": {
    "port": "8080"
  }
}
```