Welcome to `github-app-geo-project`

This project will provide a structure to host GitHub Applications.

He will be split on tree part:
- One web server that will:
  - Provide a user interface
  - Receive the WebHook from GitHub and fill a queue with them
- One demon process `process-queue` that will consume the queue, he will do most of the job :-)
- One command `send-event` that will fill the queue with events, this is to by able to trigger periodic tasks

The application is structured with modules.

Index:
- Application:
  - [Configuration](https://github.com/camptocamp/github-app-geo-project/wiki/Application-configuration).
  - [GitHub Application](https://github.com/camptocamp/github-app-geo-project/wiki/GitHub-Application).
- Project:
  - [Configuration](https://github.com/camptocamp/github-app-geo-project/wiki/Project-configuration).
  - [Configuration int](https://github.com/camptocamp/github-app-geo-project/wiki/Project-configuration-int).
- Modules:
  - [Backport](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Backport).
  - [Changelog](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Changelog).
  - [Pull request checks](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Pull-request-checks).
  - [Pull request links](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Pull-request-links).
  - [Patch](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Patch).
  - [Outdated comments](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Outdated-comments).
  - [Delete Old Workflow Job](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Delete-Old-Workflow-Job).
  - [Clean](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Clean).
  - [Versions](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Versions).
  - [Workflow](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Workflow).
  - [Audit](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Audit).
  - [Auto review merge close](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Auto-review-merge-close).
  - [Publish Dispatch](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Dispatch-Publish).
  - [Webhook](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Webhook).
- Development:
  - [Module](https://github.com/camptocamp/github-app-geo-project/wiki/Module).

