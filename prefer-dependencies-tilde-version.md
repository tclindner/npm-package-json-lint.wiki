# prefer-dependencies-tilde-version

Enabling this rule will result in an error being generated if one of the dependencies in `dependencies` is does not use a tilde version range.

## Example .npmpackagejsonlintrc configuration

```json
{
  "prefer-dependencies-tilde-version": true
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
    "gulp-npm-package-json-lint": "~0.3.0"
  }
}
```