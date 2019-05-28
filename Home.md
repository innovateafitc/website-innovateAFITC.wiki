Welcome to the website-innovateAFITC wiki!

## CI/CD
Using AWS Codepipeline to deploy files to test S3 bucket on any change of the test branch.

To reduce the number of unnecessary uploads, each developer should create a dev branch and make pull requests to the test branch.
https://console.aws.amazon.com/codesuite/codepipeline/pipelines/web-s3-deploy/view

Using Travis CI to test and deploy files to production S3 bucket on any change of the master branch.

To reduce the number of unnecessary uploads, only product owners/managers/not scrubs should approve pull requests from the test branch to the master branch. Only once the pull requests are approved will they be pushed to the live website.
https://console.aws.amazon.com/codesuite/codepipeline/pipelines/web-prod-s3-deploy/view


### Hosting
AWS S3 Bucket

Test: [http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/](http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/)

Prod: [http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/](http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/)

TravisCI: https://travis-ci.com/innovateafitc/website-innovateAFITC
AWS Codepipeline Name: web-prod-s3-deploy 

### Domain
@sonybullock
Namecheap or Godaddy?




