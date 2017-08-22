# prefer-property-order

Enabling this rule will result in an error being generated if the package.json properties are not in the specified order.

> Note: Not all properties in the preferred property order array need to be present in the package.json file. Please see the second example in the "correct examples" below as a reference. `description` is in the preferred list, but isn't included in the package.json file. 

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

### *Correct* example(s)

```json
{
  "name": "npm-package-json-lint",
  "version": "1.0.0",
  "description": "CLI app for linting package.json files."
}
```

```json
{
  "name": "npm-package-json-lint",
  "version": "1.0.0"
}
```

## History

* Updated in 2.8.1 to handle properties that aren't in the package.json file. Please see [#50](https://github.com/tclindner/npm-package-json-lint/issues/50)
* Introduced in version 2.8.0