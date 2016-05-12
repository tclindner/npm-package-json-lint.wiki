# engines-required

Enabling this rule will result in an error being generated if `engines` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "engines-required": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{

}
```

### *Correct* example(s)

```json
{
  "engines": {
    "node": ">=4.2.0",
    "npm": ">=2.14.7"
  }
}
```