## Changes

Changes are recorded in the
[chartlets.py changelog](https://github.com/bcdev/chartlets/blob/main/chartlets.py/CHANGES.md)
and the [chartlets.js changelog](https://github.com/bcdev/chartlets/blob/main/chartlets.js/CHANGES.md).

## Reporting

If you have suggestions, ideas, feature requests, or if you have identified
a malfunction or error, then please 
[post an issue](https://github.com/bcdev/chartlets/issues). 

## Contributions

If you'd like to submit code or documentation changes, we ask you to provide a 
pull request (PR) 
[here](https://github.com/bcdev/chartlets/pulls). 
For code and configuration changes, your PR must be linked to a 
corresponding issue. 

## Development

Install [Pixi](https://pixi.sh/latest/installation/), then set up the Python
development environment from the repository root:

```bash
cd chartlets.py
pixi install
pixi shell
```

### Testing and Coverage

Chartlets uses [pytest](https://docs.pytest.org/) for unit-level testing 
and coverage analysis for its Python code.

```bash
pixi run tests
pixi run coverage
```

### Coding Style

Chartlets' Python code is formatted by [black](https://black.readthedocs.io/).
Run the same Flake8 checks as CI, then apply formatting when needed:

```bash
pixi run checks
pixi run format
```

`checks` runs two tasks: `check-errors` fails on syntax errors and undefined
names, while `check-style` reports other findings without failing. They can
also be run separately with `pixi run check-errors` and `pixi run check-style`.

From the repository root, Chartlets' TypeScript code is formatted by
[prettier](https://prettier.io/).

```bash
cd chartlets.js/packages/lib
npm prettier -w .
```

### Documentation

Chartlets' documentation is built using the [mkdocs](https://www.mkdocs.org/) tool.
Documentation dependencies are included in the default Pixi environment.

Launch the following commands from `chartlets.py`. The tasks automatically
run MkDocs from the repository root, where `mkdocs.yml` lives:

```bash
pixi run doc-serve
pixi run doc-build
pixi run doc-deploy
```

## Release on GitHub

This describes the release process for chartlets.

- Check issues in progress, close any open issues that have been fixed.
- Make sure that all unit tests pass and that test coverage is 100% (or as near to 100% as practicable).
- In `chartlets.py/chartlets/version.py`, `chartlets.js/packages/lib/package.json` and `chartlets.js/packages/demo/package.json` remove the .dev suffix from version name.
- Make sure `CHANGES.md` is complete in both `chartlets.js` and `chartlets.py`. Remove the suffix (in development) from the last version headline.
- Push changes to either main or a new maintenance branch and merge (see above).
- Await results from Github Action workflow.
- Go to `chartlets/releases` and press button `“Draft a new Release”`.
    - Tag version is: `v${version}` (with a “v” prefix)
    - Release title is: `${version}` (without a “v” prefix)
    - Paste latest changes from `CHANGES.md` into field `“Describe this release”`
    - Press `“Publish release”` button
- After the release on GitHub, the Github Actions CI would run to publish both
  `chartlets.py` to `PyPi` and `chartlets.js` to `npm`.
- Create a new maintenance branch (see above)
- In `chartlets.py/chartlets/version.py`, `chartlets.js/packages/lib/package.json` and `chartlets.js/packages/demo/package.json` increase version number and append a .dev0 suffix to the version name so that it is still PEP-440 compatible.
- In `CHANGES.md` add a new version headline and attach (in development) to it.
- Push changes to either main or a new maintenance branch (see above).
- From `chartlets.py`, publish the updated documentation with `pixi run doc-deploy`.


## License

Chartlets is open source made available under the terms and conditions of the 
[MIT License](https://github.com/bcdev/chartlets/blob/main/LICENSE).

