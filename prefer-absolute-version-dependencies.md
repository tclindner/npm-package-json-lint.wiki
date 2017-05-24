# prefer-absolute-version-dependencies

Enabling this rule will result in an error being generated if one of the dependencies in `dependencies` is does not use an absolute version range.

## Example .npmpackagejsonlintrc configuration

```json
{
  "rules": {
    "prefer-absolute-version-dependencies": "error"
  }
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "dependencies": {
    "grunt-npm-package-json-lint": "~0.3.0"
  }
}
```

### *Correct* example(s)

```json
{
  "dependencies": {
    "gulp-npm-package-json-lint": "=0.3.0"
  }
}
```

## Related

* [[prefer-caret-version-dependencies]]
* [[prefer-tilde-version-dependencies]]

## History

* Introduced in version 2.4.0