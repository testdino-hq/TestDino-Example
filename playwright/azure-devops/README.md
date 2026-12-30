# TestDino Playwright Example for Azure DevOps

This example runs Playwright tests in 4 [Azure DevOps](https://azure.microsoft.com/products/devops) shards and streams the results to [TestDino](https://app.testdino.com) while the tests run. All shards appear as one run.


## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/)
- TestDino API key
- Azure DevOps project with pipelines enabled

---

## Get Your TestDino API Key

1. Sign in to [testdino](https://app.testdino.com).
2. Create an organization and project.
3. Generate an API key from the project setup or settings page.
4. Copy the key and keep it secret.

## Add The Azure DevOps Secret Variable

1. Open your Azure DevOps pipeline.
2. Edit the pipeline.
3. Open `Variables`.
4. Create a variable named `TESTDINO_TOKEN`.
5. Paste your TestDino API key.
6. Mark the variable as secret.
7. Save the pipeline.

## Use This Example

1. Copy this folder into your repository root.
2. Keep `azure-pipelines.yml` at the repository root.
3. Run:

```bash
npm ci
npx playwright install
```

4. Run the pipeline in Azure DevOps.

## Local Run

```bash
npm ci
npx playwright install
TESTDINO_TOKEN="YOUR_TESTDINO_TOKEN" npx playwright test
```

## What Happens In CI

- Azure DevOps runs 4 Playwright shards
- the `@testdino/playwright` reporter in `playwright.config.ts` streams each result to TestDino as the test finishes
- every shard uses the same `--ci-run-id`, so TestDino groups them into one run

There is no merge or upload step. Each shard also keeps its own HTML and JUnit report as a build artifact.

Full guide: [Azure DevOps setup](https://docs.testdino.com/guides/playwright-azure-devops-pipeline)

## Support

Documentation: [docs.testdino.com](https://docs.testdino.com)

Email: [support@testdino.com](mailto:support@testdino.com)

## License

[MIT](../../LICENSE)
