# npm-package-json-lint rules

Rules allow npm-package-json-lint to be fully customizable. npm-package-json-lint will only run the rules supplied. The easiest way to supply rules is via a [[.npmpackagejsonlintrc|npm-package-json-lint-rc]] file. If no rules are supplied then the following [defaults](https://github.com/tclindner/npm-package-json-lint/blob/master/src/defaultConfig.js) will be used.

> Migrating from v0.x.x to 1.x.x?

Please see [[migrating-from-v0-to-v1]]

## Configuring rules
npm-package-json-lint rules can either be run as an `error` or a `warning`.

* "warning" - run the rule as a warning
* "error" - run the rule as an error

Ex: `"require-author": "error"`

## Require node rules

> Generates an error if node is missing from package.json file

* [[require-author]]
* [[require-bin]]
* [[require-bugs]]
* [[require-bundledDependencies]]
* [[require-config]]
* [[require-contributors]]
* [[require-cpu]]
* [[require-dependencies]]
* [[require-description]]
* [[require-devDependencies]]
* [[require-directories]]
* [[require-engines]]
* [[require-files]]
* [[require-homepage]]
* [[require-keywords]]
* [[require-license]]
* [[require-main]]
* [[require-man]]
* [[require-name]]
* [[require-optionalDependencies]]
* [[require-os]]
* [[require-peerDependencies]]
* [[require-preferGlobal]]
* [[require-private]]
* [[require-publishConfig]]
* [[require-repository]]
* [[require-scripts]]
* [[require-version]]

## Type rules

> Generates an error if node's value doesn't have the correct data type

* [[bin-type]]
* [[config-type]]
* [[cpu-type]]
* [[dependencies-type]]
* [[description-type]]
* [[devDependencies-type]]
* [[directories-type]]
* [[engines-type]]
* [[files-type]]
* [[homepage-type]]
* [[keywords-type]]
* [[license-type]]
* [[main-type]]
* [[man-type]]
* [[name-type]]
* [[optionalDependencies-type]]
* [[os-type]]
* [[peerDependencies-type]]
* [[preferGlobal-type]]
* [[private-type]]
* [[repository-type]]
* [[scripts-type]]
* [[version-type]]


## Valid value rules

> Generates an error if node's value doesn't match one of the values in the supplied array

* [[valid-values-author]]
* [[valid-values-private]]
* [[valid-values-license]]

## Dependency rules

> Generates an error if dependencies fail to meet the rules requirements

* dependencies
  * [[no-restricted-dependencies]]
  * [[no-restricted-pre-release-dependencies]]
  * [[prefer-no-version-zero-dependencies]]
  * [[prefer-caret-version-dependencies]]
  * [[prefer-tilde-version-dependencies]]
* devDependencies
  * [[no-restricted-devDependencies]]
  * [[no-restricted-pre-release-devDependencies]]
  * [[prefer-no-version-zero-devDependencies]]
  * [[prefer-caret-version-devDependencies]]
  * [[prefer-tilde-version-devDependencies]]


## Format rules

> Generates an error if node's value fails to meet the format requirements

* [[name-format]]
* [[version-format]]


## Deprecated node rules

> Generates an error if the node is present

* [[prefer-no-engineStrict]]