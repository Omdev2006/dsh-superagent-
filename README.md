# DeepSeek Harness SuperAgent — Testing Repository

This repository is a sandbox for testing **DeepSeek Harness SuperAgent**, the ticket-driven orchestration layer of DeepSeek Harness.

It intentionally contains no production code. The repository exists so that SuperAgent workflows can be exercised end to end in a low-risk public place.

## What is tested here

- Intake of triggers from GitHub issues and comments
- Routing of accepted work into tickets and worker assignments
- Worker investigation, implementation, and pull request creation
- Review handling, CI checks, and the ticket lifecycle

## How work happens here

- Requests are proposed as GitHub issues.
- SuperAgent workers pick up accepted requests on `agent/<ticket-name>` branches and open pull requests.
- Pull requests are reviewed and merged through the normal GitHub flow.

## Notes

- The contents of this repository may be changed or reset at any time; do not depend on them.
- This repository is not documentation for DeepSeek Harness. See the DeepSeek Harness project for that.
