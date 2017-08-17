# prefer-property-order

Enabling this rule will result in an error being generated if the package.json properties are not in the specified order.

## Example .npmpackagejsonlintrc configuration

```json
{
  "rules": {
    "prefer-property-order": ["error", [
      "name",
      "version",
      "description"
    ]]
  }
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "name": "npm-package-json-lint",
  "description": "CLI app for linting package.json files.",
  "version": "1.0.0"
}
```

```json
{
  "name": "npm-package-json-lint",
  "version": "1.0.0"
}
```

### *Correct* example(s)

```json
{
  "name": "npm-package-json-lint",
  "version": "1.0.0",
  "description": "CLI app for linting package.json files."
}
```

## History

* Introduced in version 2.8.0