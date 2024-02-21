## Create

To create a module you should implement the interface `github_app_geo_project.module.Module`

Then provide it as a `ghci.module` [entry point](https://packaging.python.org/en/latest/specifications/entry-points/), if you use Poetry with something like:
```toml
[tool.poetry.plugins."ghci.module"]
changelog = "github_app_geo_project.module.changelog:Changelog"
```

## Use

To use it, it should be adder in the application module, in the `production.ini` file in the key `application.<application>.modules`

Then some configuration should be added in the application configuration profiles or in the repositories in the configuration file, using the main key as the module entrypoint name.