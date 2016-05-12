# license-required

Enabling this rule will result in an error being generated if `license` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "license-required": true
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
  "license": "MIT"
}
```