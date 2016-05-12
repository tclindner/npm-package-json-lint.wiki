# bugs-recommended

Enabling this rule will result in a warning being generated if `bugs` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "bugs-recommended": true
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
  "bugs": {
    "url": "https://github.com/tclindner/npm-package-json-lint/issues"
  }
}
```