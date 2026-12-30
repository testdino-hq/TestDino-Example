# TestDino Playwright Example for CircleCI

This example runs Playwright tests in 4 [CircleCI](https://circleci.com/) shards and streams the results to [TestDino](https://app.testdino.com) while the tests run. All shards appear as one run.


## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/)
- TestDino API key
- CircleCI account for CircleCI usage

---

## Get Your TestDino API Key

1. Sign in to [testdino](https://app.testdino.com).
2. Create an organization and project.
3. Generate an API key from the project setup or settings page.
4. Copy the key and keep it secret.

## Add The CircleCI Environment Variable

1. Open your project in CircleCI.
2. Go to `Project Settings`.
3. Open `Environment Variables`.
4. Click `Add Environment Variable`.
5. Set the name to `TESTDINO_TOKEN`.
6. Paste your TestDino API key as the value.
7. Save the variable.

## Use This Example

1. Copy this folder into your repository root.
2. Keep `.circleci/config.yml` in the same location.
3. Run:

```bash
npm ci
npx playwright install
```

4. Push a commit to trigger the pipeline.

## Local Run

```bash
npm ci
npx playwright install
TESTDINO_TOKEN="YOUR_TESTDINO_TOKEN" npx playwright test
```

## What Happens In CI

- CircleCI runs 4 Playwright shards
- the `@testdino/playwright` reporter in `playwright.config.ts` streams each result to TestDino as the test finishes
- every shard uses the same `--ci-run-id`, so TestDino groups them into one run

There is no merge or upload step. Each shard also keeps its own HTML and JUnit report as a build artifact.

Full guide: [CircleCI setup](https://docs.testdino.com/guides/playwright-circle-ci-cli)

## Support

Documentation: [docs.testdino.com](https://docs.testdino.com)

Email: [support@testdino.com](mailto:support@testdino.com)

## License

[MIT](../../LICENSE)
