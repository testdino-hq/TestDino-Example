# TestDino Playwright Example for GitLab CI

This example runs Playwright tests in 4 [GitLab CI/CD](https://about.gitlab.com/) shards and streams the results to [TestDino](https://app.testdino.com) while the tests run. All shards appear as one run.


## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/)
- TestDino API key
- GitLab account for GitLab CI/CD usage

---

## Get Your TestDino API Key

1. Sign in to [testdino](https://app.testdino.com).
2. Create an organization and project.
3. Generate an API key from the project setup or settings page.
4. Copy the key and keep it secret.

## Add The GitLab CI/CD Variable

1. Go to your GitLab project.
2. Open `Settings` -> `CI/CD`.
3. Expand `Variables`.
4. Create a variable named `TESTDINO_TOKEN`.
5. Paste your TestDino API key.

## Use This Example

1. Copy this folder into your repository root.
2. Keep `.gitlab-ci.yml` at the repository root.
3. Run:

```bash
npm ci
npx playwright install
```

4. Push a commit or run the pipeline from GitLab.

## Local Run

```bash
npm ci
npx playwright install
TESTDINO_TOKEN="YOUR_TESTDINO_TOKEN" npx playwright test
```

## What Happens In CI

- GitLab CI/CD runs 4 Playwright shards
- the `@testdino/playwright` reporter in `playwright.config.ts` streams each result to TestDino as the test finishes
- every shard uses the same `--ci-run-id`, so TestDino groups them into one run

There is no merge or upload step. Each shard also keeps its own HTML and JUnit report as a build artifact.

Full guide: [GitLab CI/CD setup](https://docs.testdino.com/guides/playwright-gitlab-ci-setup)

## Support

Documentation: [docs.testdino.com](https://docs.testdino.com)

Email: [support@testdino.com](mailto:support@testdino.com)

## License

[MIT](../../LICENSE)
