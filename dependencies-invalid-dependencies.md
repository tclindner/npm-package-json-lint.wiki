# dependencies-invalid-dependencies

Enabling this rule will result in an error being generated if one of the dependencies in `dependencies` is equal to one of the values in the array of invalid dependencies.

## Example .npmpackagejsonlintrc configuration

```json
{
  "dependencies-invalid-dependencies": [
    "grunt-npm-package-json-lint"
  ]
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "dependencies": {
    "grunt-npm-package-json-lint": "^0.3.0"
  }
}
```

### *Correct* example(s)

```json
{
  "dependencies": {
    "gulp-npm-package-json-lint": "^0.3.0"
  }
}
```