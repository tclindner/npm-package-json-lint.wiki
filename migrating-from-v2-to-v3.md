v3.0.0 Migration Guide

**WORK IN PROGRESS 🤓 **

> FYI: v3 drops support for Node 4 and 5. If you need support for versions of Node that have reached EOL, please use v2.

npm-package-json-lint's cli has been renamed from `pjl-cli` to `npmPkgJsonLint`. The cli interface has also changed. Multiple patterns can now specified. Please use the following examples to help get started.

```bash
$ npmPkgJsonLint .
```

> Looks for all `package.json` files in the project. The CLI engine automatically looks for relevant config files for each package.json file that is found.

```bash
$ npmPkgJsonLint ./packages
```

> Looks for all `package.json` files in the `packages` directory. The CLI engine automatically looks for relevant config files for each package.json file that is found.

```bash
$ npmPkgJsonLint ./package1 ./package2
```

> Looks for all `package.json` files in the `package1` and `package2` directories. The CLI engine automatically looks for relevant config files for each package.json file that is found.

```bash
$ npmPkgJsonLint -c ./config/.npmpackagejsonlintrc.json .
```

> Looks for all `package.json` files in the project. The CLI engine automatically looks for relevant config files for each package.json file that is found. The CLI also merges the config found in `./config/.npmpackagejsonlintrc.json`

```bash
$ npmPkgJsonLint --configFile ./config/npmpackagejsonlint.config.json .
```

> Same as above using the long form for specifying config files.

```bash
$ npmPkgJsonLint -q .
```

> Looks for all `package.json` files in the project. The CLI engine automatically looks for relevant config files for each package.json file that is found. Removes any warnings from the output.

```bash
$ npmPkgJsonLint --quiet ./packages
```

> Looks for all `package.json` files in the `packages` directory. The CLI engine automatically looks for relevant config files for each package.json file that is found. Removes any warnings from the output using the long form for quieting output.

## Node API

npm-package-json-lint exports to main objects: `CLIEngine` and `NpmPackageJsonLint`.

NpmPackageJsonLint has one main method, `lint`. Here is an example of how to use it:

```
const NpmPackageJsonLint = require('npm-package-json-lint').NpmPackageJsonLint;

const npmPackageJsonLint = new NpmPackageJsonLint();
const results = npmPackageJsonLint.lint(packageJsonDataAsObject, configObject);
```

The output of the lint will looks like this:

```
{
  results: [
    {
      filePath: './package.json',
      issues: [
        {
          lintId: 'require-name',
          severity: 'error',
          node: 'name',
          lintMessage: 'dummyText'
        }
      ],
      errorCount: 1,
      warningCount: 0
    }
  ],
  errorCount: 1,
  warningCount: 0
}
```


CLIEngine has one primary methods, `executeOnPackageJsonFiles`. Here is an example of how to use it:

```
const CLIEngine = require('npm-package-json-lint').CLIEngine;

const cliEngineOptions = {
  configFile: '',
  cwd: process.cwd(),
  useConfigFiles: true,
  rules: {}
};
const patterns = ['.'];

const cliEngine = new CLIEngine(cliEngineOptions);
const results = cliEngine.executeOnPackageJsonFiles(patterns);
```

There are three additional public methods that are exposed:

`getErrorResults` - Used to filter at all warnings from results. This also sets all of the warning counts in the results to 0.

`executeOnPackageJsonObject` - Run a given packageJsonObj. There are two parameters:

  {Object} packageJsonObj An object representation of a package.json file.
  {String} filename       An optional string representing the texts filename.

`getConfigForFile` - Gets a configuration object for the given file using npm-package-json-lint's configuration rules.

  {String} filePath The path of the file to get configuration for.


Please see the [release notes](https://github.com/tclindner/npm-package-json-lint/releases/tag/v3.0.0) for additional changes introduced in v3.0.0. 