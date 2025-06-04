Module used to dispatch publishing events.

### Functionality Details

This module automates the dispatching of publishing events created by [`tag-publish`](https://github.com/camptocamp/tag-publish) to Argo CD repositories. It ensures that updates are propagated efficiently across the repositories managed by Argo CD.

- **Event Dispatching**: Listens for publishing events and forwards them to the appropriate Argo CD repositories.
- **Integration with `tag-publish`**: Works seamlessly with the `tag-publish` tool to handle version tagging and publishing workflows.

### Configuration Options

The configuration for this module should be provided in the `DISPATCH_PUBLISH_CONFIG` environment variable. Example options include:

- `repositories`: A list of Argo CD repositories to dispatch events to.
- `event_types`: Types of events to dispatch (e.g., `tag`, `release`).
- `retry_policy`: Policy for retrying failed dispatches.

### Example Configuration

```yaml
repositories:
  - "repo1"
  - "repo2"
  - "repo3"
event_types:
  - "tag"
  - "release"
retry_policy:
  max_retries: 3
  delay: 5s
```

### Usage Notes

- Ensure the `DISPATCH_PUBLISH_CONFIG` environment variable is correctly set and points to a valid configuration file.
- Use the `retry_policy` option to handle transient errors during event dispatching.
- Regularly review the configuration to ensure it aligns with your project's needs.

[Configuration reference](https://github.com/camptocamp/github-app-geo-project/blob/master/DISPATCH-PUBLISH-CONFIG.md).
