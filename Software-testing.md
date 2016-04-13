# Setup

## Database

Create an `opencollective_e2e` database accessible to user `opencollective`; each e2e test will reset its schema as required.

## Code

Check out `api`, `website` and `app` Git repositories, preserving their original directory names.

## Environment

Create `.env` files in your `api`, `website` and `app` checkouts:

### api env file
```
NODE_ENV=development
WEBSITE_DIR=/path/to/your/opencollective/website
APP_DIR=/path/to/your/opencollective/app
```

### website and app env files
```
NODE_ENV=development
API_DIR=/path/to/your/opencollective/api
```

# Test

All tests can be run on `api`, `website` and `app` using `npm test`. This will execute unit- and e2e-tests for the repo.

For finer control (e.g. running a single unit- or e2e-test, or easily launching some components), have a look at `package.json` `test` target.
