# TestDino Playwright Example for Jenkins

This example runs Playwright tests in 4 [Jenkins](https://www.jenkins.io/) shards and streams the results to [TestDino](https://app.testdino.com) while the tests run. All shards appear as one run.


## Prerequisites

- [Node.js](https://nodejs.org/) v18+
- [npm](https://www.npmjs.com/)
- TestDino API key
- Jenkins instance with pipeline support

---

## Get Your TestDino API Key

1. Sign in to [testdino](https://app.testdino.com).
2. Create an organization and project.
3. Generate an API key from the project setup or settings page.
4. Copy the key and keep it secret.

## Add The Jenkins Credential

1. Open Jenkins.
2. Go to `Manage Jenkins` -> `Credentials`.
3. Open the store where you want to add the secret.
4. Click `Add Credentials`.
5. Set `Kind` to `Secret text`.
6. Paste your TestDino API key into `Secret`.
7. Set the `ID` to `TESTDINO_TOKEN`.
8. Save the credential.

## Use This Example

1. Copy this folder into your repository root.
2. Keep `Jenkinsfile` at the repository root.
3. Run:

```bash
npm ci
npx playwright install
```

4. Run the Jenkins pipeline.

## Local Run

```bash
npm ci
npx playwright install
TESTDINO_TOKEN="YOUR_TESTDINO_TOKEN" npx playwright test
```

## What Happens In CI

- Jenkins runs 4 Playwright shards
- the `@testdino/playwright` reporter in `playwright.config.ts` streams each result to TestDino as the test finishes
- every shard uses the same `--ci-run-id`, so TestDino groups them into one run

There is no merge or upload step. Each shard also keeps its own HTML and JUnit report as a build artifact.

Full guide: [Jenkins setup](https://docs.testdino.com/guides/playwright-jenkins)

## Support

Documentation: [docs.testdino.com](https://docs.testdino.com)

Email: [support@testdino.com](mailto:support@testdino.com)

## License

[MIT](../../LICENSE)
