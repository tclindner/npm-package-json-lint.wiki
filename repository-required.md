# repository-required

Enabling this rule will result in an error being generated if `repository` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "repository-required": true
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
  "repository": {
    "type": "git",
    "url": "https://github.com/tclindner/npm-package-json-lint.git"
  }
}
```