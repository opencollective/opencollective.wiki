Tests are intended to be run either on development machines (`NODE_ENV=development`) or on a test server such as circleci (`NODE_ENV=test`). This documentation concentrates on the development testing experience.

# Setup

We use [nightwatch](http://nightwatchjs.org) for our end-to-end (e2e) testing. To run it on your machine you will have to first install Selenium and the Google Chrome Driver manually.

## Install Selenium

Download the [selenium-server-standalone-2.44.0.jar](http://selenium-release.storage.googleapis.com/2.44/selenium-server-standalone-2.44.0.jar) and move it to `bin/selenium-server-standalone-2.44.0.jar`

On MacOSX Yosemite, you might also need to install Java (yes, I know... don't look at me this way...). You can download it from [this page](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).

## Install the Chrome Driver

Download the chrome driver from http://chromedriver.storage.googleapis.com/, unzip it and move it to `test/lib/chromedriver`

## Database

Create an `opencollective_e2e` database accessible to user `opencollective`; each e2e test will reset its schema as required.

    $> createdb opencollective_e2e

## Code

Check out `api`, `website` and `app` Git repositories, preserving their original directory names.

    $> git clone https://github.com/OpenCollective/api.git
    $> git clone https://github.com/OpenCollective/website.git
    $> git clone https://github.com/OpenCollective/app.git

(if you only want to test `api`, you don't need to checkout the other repos. But if you want to test `website` or `app`, you will have to also checkout the `api`).

## Environment

Create `.env` files in your `api`, `website` and `app` checkouts:

**`api/.env` file**
```
NODE_ENV=development
WEBSITE_DIR=/path/to/your/opencollective/website
APP_DIR=/path/to/your/opencollective/app
```

**`website/.env` and `app/.env` files**
```
NODE_ENV=development
API_DIR=/path/to/your/opencollective/api
```

# Test

All tests can be run on `api`, `website` and `app` using `npm test`. This will execute unit- and e2e-tests for the repo.

For finer control (e.g. running a single unit- or e2e-test, or easily launching some components), have a look at `package.json` `pretest`, `test` and `posttest` targets.