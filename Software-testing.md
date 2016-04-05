# Local end-to-end testing

A locally running database plus three processes are required to run either `website` or `app` e2e tests fully locally. First make sure that an `opencollective_test` database has been created. Each test will reset its schema as required.

- in a terminal in `api` directory, run API against the test database: `npm run testserver`

## Website testing

- in a new terminal in `website` directory, run website against the API: `npm run dev` or `npm start`
- in a new terminal in `website` directory, run e2e tests against website: `npm run nightwatch`. Alternately, the entire website tests can be run with `npm test`.

## App testing

- in a new terminal in `app` directory, run app against the API: `npm run dev` or `npm start`
- in a new terminal in `app` directory, run e2e tests against app: `npm run nightwatch`. Alternately, the entire app tests can be run with `npm test`.
