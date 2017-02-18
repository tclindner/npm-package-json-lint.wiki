# scripts-type

Enabling this rule will result in an error being generated if the value in `scripts` is not an object.

## Example .npmpackagejsonlintrc configuration

```json
{
  "rules": {
    "scripts-type": "error"
  }
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "scripts": 1
}
```

```json
{
  "scripts": ["install", "bower install"]
}
```

```json
{
  "scripts": "install: bower install"
}
```

### *Correct* example(s)

```json
{
  "scripts": {
    "install": "bower install"
  }
}
```

## History

* Introduced in version 0.1.0