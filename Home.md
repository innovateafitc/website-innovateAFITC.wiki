Welcome to the website-innovateAFITC wiki!

## CI/CD
Using AWS CodePipeline to upload files to test S3 bucket on any change of the test branch.

To reduce the number of unnecessary uploads, each developer should create a dev branch and make pull requests to the test branch.
https://console.aws.amazon.com/codesuite/codepipeline/pipelines/web-s3-deploy/view

Using AWS CodePipeline to upload files to production S3 bucket on any change of the master branch.

To reduce the number of unnecessary uploads, only product owners/managers/not scrubs should approve pull requests from the test branch to the master branch.
https://console.aws.amazon.com/codesuite/codepipeline/pipelines/web-prod-s3-deploy/view

### Hosting
AWS S3 Bucket

Test: [http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/](http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/)

Prod: [http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/](http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/)

### Domain
@sonybullock
Namecheap or Godaddy?




