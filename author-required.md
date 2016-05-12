# author-required

Enabling this rule will result in an error being generated if `author` is missing from the package.json file.

## Example .npmpackagejsonlintrc configuration

```json
{
  'author-required': true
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
  "author": "Thomas Lindner"
}
```