In your repository, you can add a file named `.github/ghci.yaml`.

[PROJECT-CONFIG.md](https://github.com/camptocamp/github-app-geo-project/blob/master/PROJECT-CONFIG.md), you will find the JSON schema with the module configuration on the running server.

Example:
```yaml
# yaml-language-server: $schema=https://<server>/schema.json

profile: <the wanted profile>

<module>:
  <module_configuration>
```

You can also get some information related to the installed modules on the main server page.

And you also will have some information for each repository on the URL: `<server>/project/<owner>/<repository>`.

If branches other than the default one are in production, you should add a [SECURITY.md](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md) file.

This application is made to work well with:
- [pre-commit](https://github.com/camptocamp/c2cciutils/wiki/Pre%E2%80%90commit-integration).
- [Renovate](https://github.com/camptocamp/c2cciutils/wiki/Renovate-integration).
