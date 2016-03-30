# Local end-to-end testing

A locally running database plus three processes are required to run e2e tests fully locally. First make sure that an `opencollective_test` database has been created. Each test will reset its schema as required.

- in a terminal in `api` directory, run API against the test database: `npm run testserver`
- in a new terminal in `website` directory, run website against the API: `npm run dev` or `npm start`
- in a new terminal in `website` directory, run e2e tests against website: ´npm run nightwatch`. Alternately, the entire website tests can be run with `npm test`.

TODO allow `app` to similarly run against local test API rather than remote test API.