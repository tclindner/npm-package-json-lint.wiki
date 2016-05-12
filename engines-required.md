# engines-required

Enabling this rule will result in an error being generated if `engines` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "engines-required": true
}
```

## Rule Details

### *Incorrect* example

```json
{

}
```

### *Correct* example

```json
{
  "engines": {
    "node": ">=4.2.0",
    "npm": ">=2.14.7"
  }
}
```