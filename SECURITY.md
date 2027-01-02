# Security policy

This policy covers every repository in the switchyard-hq organisation that has no policy of its own.

## Supported versions

Switchyard is pre-1.0 and has no releases yet. Security fixes go into each repository's `main`.

## Reporting a vulnerability

Please **do not open a public issue**. Use GitHub's private vulnerability reporting: on the affected repository, go to **Security → Report a vulnerability**. If you are not sure which repository it is, report it on [switchyard-platform](https://github.com/switchyard-hq/switchyard-platform).

You should get a first response within 7 days. Please include steps to reproduce and the impact you expect.

## Data policy

No service logs the text of prompts or completions, and llm-gateway never stores it. Credentials are never written to logs, traces or error messages.

The two optional services store some text, after a check that removes or refuses pay and personal data. No such check is perfect.

- **knowledge-base** stores the text of the files given to it, until they are deleted. It stores neither questions nor answers.
- **agent-runner** stores each run's goal and drafted ticket for 90 days after the run ended, or until the team deletes the run. What the agents found is kept only while the run is open.
