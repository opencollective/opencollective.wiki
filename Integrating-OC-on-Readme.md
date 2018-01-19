## Usage

To get help generating an integration like [this](https://github.com/mochajs/mocha#backers) or [this](https://github.com/babel/babel#backers), follow these steps.

0. Install [Macdown](https://macdown.uranusjr.com/) to make it easy to compare PRs in the last step

1. Clone opencollective-cli

    ```bash
    $ git clone https://github.com/opencollective/opencollective-cli
    ```


2. Checkout `setup` branch

    ```bash
    $ git checkout setup
    ```

3. Build

    ```bash
    $ npm run build`
    ```

4. Get a personal token from [GitHub's token page](https://github.com/settings/tokens).

5. Create a file in your home directory (on Mac OS X or Linux) called `.opencollective.json` and add token in it: 

    ```json 
    { "github_token": "[YOUR_TOKEN]" }
    ```

6. Run cli for a given repo

    ```bash
    $ ./dist/bin/opencollective.js setup -r [repo_owner/repo_name] -i
    ```

    Ex: To integrate with MochaJS (https://github.com/mochajs/mocha), run `./dist/bin/opencollective.js setup -r mochajs/mocha -i`. `-i` makes it interactive.

7. Answer to questions - usually defaults are good to go with. Verify that the slug of project is same as what's in the database.

Any issues? Visit #engineering on [slack.opencollective.com](https://slack.opencollective.com)