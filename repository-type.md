# repository-type

Enabling this rule will result in an error being generated if the value in `repository` is not either a string nor an object.

## Example .npmpackagejsonlintrc configuration

```json
{
  "repository-type": true
}
```

## Rule Details

### *Incorrect* example(s)

```json
{
  "repository": 1
}
```

```json
{
  "repository": ["https://github.com/tclindner/npm-package-json-lint.git"]
}
```

### *Correct* example(s)

```json
{
  "repository": "tclindner/npm-package-json-lint"
}
```

```json
{
  "repository": {
    "type": "git",
    "url": "https://github.com/tclindner/npm-package-json-lint.git"
  }
}
```