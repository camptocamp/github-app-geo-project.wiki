In your repository, you can add a file named `.github/github-app-geo-project.yaml`.

[PROJECT-CONFIG.md](https://github.com/camptocamp/github-app-geo-project/blob/master/PROJECT-CONFIG.md), you will find the JSON schema with the module configuration on the running server.

Example:
```yaml
# yaml-language-server: $schema=https://<server>/schema.json

profile: <the wanted profile>

<module>:
  <module_configuration>
```

