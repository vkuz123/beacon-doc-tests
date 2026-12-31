# Beacon doc tests

Beacon is a sample product: a small command-line tool for API keys that keeps its state in a local folder. It has no server and no real keys. Its documentation is written in [Topicary](https://www.topicary.com), and this repository tests that documentation with [Doc Detective](https://doc-detective.com).

## What runs

`.github/workflows/doc-tests.yml` is the workflow that Topicary generates, unchanged. On each push to `main`, and every Monday, it runs the specs in `doc-tests/`:

- `rotate-procedure.spec.json` runs the commands of the published page "Rotate an API key" and compares a screenshot of its instruction with `baselines/rotate-procedure.png`.
- `create-control.spec.json` checks that the page "Create an API key" is there.

The result goes to Topicary, signed with a repository secret. A difference between the page and the approved screenshot becomes a task for the writer.

## Run the sample product

You need Node.js 24.

```sh
npm test
node src/beacon.mjs key create --name demo
node src/beacon.mjs key rotate --id key-demo
```
