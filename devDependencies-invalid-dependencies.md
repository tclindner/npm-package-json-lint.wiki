# devDependencies-invalid-dependencies

Enabling this rule will result in an error being generated if one of the dependencies in `devDependencies` is equal to one of the values in the array of invalid dependencies.

## Example .npmpackagejsonlintrc configuration

```json
{
  "devDependencies-invalid-dependencies": [
    "grunt-npm-package-json-lint"
  ]
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "devDependencies": {
    "grunt-npm-package-json-lint": "^0.3.0"
  }
}
```

### *Correct* example(s)

```json
{
  "devDependencies": {
    "gulp-npm-package-json-lint": "^0.3.0"
  }
}
```