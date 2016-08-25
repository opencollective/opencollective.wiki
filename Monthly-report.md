To manually run the monthly report:

1- Update the template: https://github.com/OpenCollective/opencollective-api/blob/master/templates/emails/group.monthlyreport.hbs

2- Run bash on heroku production: 

    heroku run bash --app opencollective-prod-api

3- Run the monthly cron job manually:

    npm run cron:monthly


If you want to only run it for certain collectives, modify the `query` here: https://github.com/OpenCollective/opencollective-api/blob/master/cron/monthly/email-report.js#L30