# prefer-tilde-version-devDependencies

Enabling this rule will result in an error being generated if one of the dependencies in `devDependencies` is does not use a tilde version range.

## Example .npmpackagejsonlintrc configuration

```json
{
  "prefer-tilde-version-devDependencies": true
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
    "gulp-npm-package-json-lint": "~0.3.0"
  }
}
```