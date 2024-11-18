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
  - [Audit](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Audit).
  - [Auto review merge close](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Auto-review-merge-close).
  - [Changelog](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Changelog).
  - [Delete Old Workflow Job](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Delete-Old-Workflow-Job).
  - [Patch](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Patch).
  - [Pull request checks](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Pull-request-checks).
  - [Pull request links](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Pull-request-links).
  - [Versions](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Versions).
  - [Workflow](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Workflow).
  - [Publish Dispatch](https://github.com/camptocamp/github-app-geo-project/wiki/Module-%E2%80%90-Dispatch-Publish).
- Developement:
  - [Module](https://github.com/camptocamp/github-app-geo-project/wiki/Module).

