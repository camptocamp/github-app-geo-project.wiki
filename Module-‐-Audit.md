A module that does some audit stuff on the project:
- Check for critical vulnerabilities (Snyk)
- Create a pull request for auto fixable issues (Snyk)
  - Create an issue on error
  - Create an issue if the pull request is open for more than 5 days
- Crete a pull request with the updated version in the `ci/dpkg.yaml` files
  - Create an issue if the pull request is open for more than 5 days

Currently, the module checks the CVE on the dependency, he didn't check the code neither the generated Docker images.

The result will be put in the dashboard issue.

This module will get the stabilization branch from the [`SECURITY.md`](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md) file.

[Configuration reference](https://github.com/camptocamp/github-app-geo-project/blob/master/AUDIT-CONFIG.md).