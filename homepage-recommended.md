# homepage-recommended

Enabling this rule will result in a warning being generated if `homepage` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "homepage-recommended": true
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
  "homepage": "https://github.com/tclindner/npm-package-json-lint"
}
```