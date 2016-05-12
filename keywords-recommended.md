# keywords-recommended

Enabling this rule will result in a warning being generated if `keywords` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "keywords-recommended": true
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
  "keywords": ["linter", "package"]
}
```