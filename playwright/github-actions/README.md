# TestDino Playwright Example for GitHub Actions

This example runs Playwright tests in 4 [GitHub Actions](https://github.com/features/actions) shards and streams the results to [TestDino](https://app.testdino.com) while the tests run. All shards appear as one run.

## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/)
- TestDino API key
- GitHub account for GitHub Actions usage

---

## Get Your TestDino API Key

1. Sign in to [testdino](https://app.testdino.com).
2. Create an organization and project.
3. Generate an API key from the project setup or settings page.
4. Copy the key and keep it secret.

## Add The GitHub Secret

1. Go to `Settings` -> `Secrets and variables` -> `Actions`.
2. Create a repository secret named `TESTDINO_TOKEN`.
3. Paste your TestDino API key.

## Use This Example

1. Copy this folder into your repository root.
2. Keep `.github/workflows/playwright.yml` in the same location.
3. Run:

```bash
npm ci
npx playwright install
```

4. Push a commit or open a pull request.

## Local Run

```bash
npm ci 
npx playwright install
TESTDINO_TOKEN="YOUR_TESTDINO_TOKEN" npx playwright test
```

## What Happens In CI

- GitHub Actions runs 4 Playwright shards
- the `@testdino/playwright` reporter in `playwright.config.ts` streams each result to TestDino as the test finishes
- every shard uses the same `--ci-run-id`, so TestDino groups them into one run

There is no merge or upload step. Each shard also keeps its own HTML and JUnit report as a build artifact.

Full guide: [GitHub Actions setup](https://docs.testdino.com/guides/playwright-github-actions)

## Support

Documentation: [docs.testdino.com](https://docs.testdino.com)

Email: [support@testdino.com](mailto:support@testdino.com)

## License

[MIT](../../LICENSE)
