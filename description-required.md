# description-required

Enabling this rule will result in an error being generated if `description` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  "description-required": true
}
```

## Rule Details

### *Incorrect* example

```json
{

}
```

### *Correct* example

```json
{
  "description": "CLI app for linting package.json files."
}
```