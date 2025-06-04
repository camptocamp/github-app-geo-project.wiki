<!-- filepath: /home/sbrunner/workspace/github-app-geo-project/github_app_geo_project/module/delete_old_workflow_runs/Delete_Old_Workflow_Job.md -->
Deletes the old workflow jobs.

### Functionality Details

This module automates the cleanup of old workflow runs in a repository. It helps maintain a tidy and efficient CI/CD environment by removing outdated workflow jobs that are no longer needed.

- **Workflow Run Deletion**: Identifies and deletes workflow runs based on age or other criteria.
- **Retention Policy**: Ensures that only workflow runs meeting the specified conditions are deleted, preserving important historical data.

### Configuration Options

You can configure the delete old workflow jobs module using the `.github/ghci.yaml` file or a similar configuration file. Example options include:

- `delete_old_workflow_runs.enabled`: Enable or disable the module (default: `true`)
- `delete_old_workflow_runs.retention_days`: Number of days to retain workflow runs (default: `30`)
- `delete_old_workflow_runs.excluded_workflows`: List of workflows to exclude from deletion.

### Example Configuration

```yaml
delete_old_workflow_runs:
  enabled: true

[Configuration reference](https://github.com/camptocamp/github-app-geo-project/blob/master/DELETE-OLD-WORKFLOW-RUN-CONFIG.md).
