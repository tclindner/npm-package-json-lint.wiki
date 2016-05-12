# name-required

Enabling this rule will result in an error being generated if `name` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "name-required": true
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
  "name": "npm-package-json-lint"
}
```