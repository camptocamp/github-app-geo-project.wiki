Create a transversal dashboard with all the failing workflows.

### Functionality Details

This module aggregates information about failing workflows across multiple branches and repositories into a single dashboard. It helps maintainers quickly identify and address issues affecting the project's CI/CD pipelines.

- **Dashboard Creation**: Collects data from failed workflows and organizes it into a centralized dashboard.
- **Branch Stabilization**: Uses the [`SECURITY.md`](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md) file from the default branch to identify stabilization branches.
- **Workflow Analysis**: Provides insights into recurring issues and trends in workflow failures.

### Configuration Options

You can configure the workflow module using the `.github/ghci.yaml` file or a similar configuration file. Example options include:

- `workflow.enabled`: Enable or disable the workflow module (default: `true`)
- `workflow.dashboard`: Enable or disable dashboard creation (default: `true`)
- `workflow.stabilization_branches`: Specify branches to include in the analysis (default: derived from `SECURITY.md`)

### Example Configuration

```yaml
workflow:
  enabled: true
  dashboard: true
  stabilization_branches:
    - "main"
    - "release/*"
```

### Usage Notes

- Ensure the `SECURITY.md` file is up-to-date and accurately reflects the stabilization branches.
- Use the dashboard to prioritize fixes for workflows affecting critical branches.
- Regularly review the dashboard
