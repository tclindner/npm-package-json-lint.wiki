# version-required

Enabling this rule will result in an error being generated if `version` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "version-required": true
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
  "version": "1.0.0"
}
```