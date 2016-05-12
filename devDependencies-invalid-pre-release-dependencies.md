# devDependencies-invalid-pre-release-dependencies

Enabling this rule will result in an error being generated if one of the dependencies in `devDependencies` has a is equal to one of the values in the array of invalid dependencies and it has a pre-release version specified.

## Example .npmpackagejsonlintrc configuration

```json
{
  "devDependencies-invalid-pre-release-dependencies": [
    "grunt-npm-package-json-lint"
  ]
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "devDependencies": {
    "grunt-npm-package-json-lint": "^1.0.0-beta.1"
  }
}
```

### *Correct* example(s)

```json
{
  "devDependencies": {
    "gulp-npm-package-json-lint": "^^1.0.0"
  }
}
```