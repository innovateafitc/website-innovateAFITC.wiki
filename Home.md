Welcome to the website-innovateAFITC wiki!

# Domain
Managed by @sonybullock
Namecheap or Godaddy?

http://www.innovateafitc.com/
http://test.innovateafitc.com/

# CI/CD

### Version Control
Git // GitHub

### Build 
N/A

### Unit Test
Triggered by pull request

Scanning HTML file with html-proofer gem

### Deploy To Test
Triggered by any changes to test branch.

To reduce the number of unnecessary uploads, each developer should create a dev branch and make pull requests to the test branch.

### Quality Assurance Testing
[Front End Checklist](https://frontendchecklist.io)
Generate report after every major release.

### Deploy To Production
Triggered by any changes to master branch.

To reduce the number of unnecessary uploads, only product owners/managers/not scrubs should approve pull requests from the test branch to the master branch. Only once the pull requests are approved will they be pushed to the live website.

### Measure & Validate
After each new release, run website grader and track progress.

### Production Feedback
Could add contact page [Formspree](https://formspree.io/) or [Drift](https://www.drift.com/) 

[13 free website and marketing grader tools](https://blog.bannersnack.com/13-free-website-and-marketing-grader-tools/)

### Hosting
**AWS S3 Buckets**

Test: [http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/](http://innovateafitc.test.s3-website-us-east-1.amazonaws.com/)

Prod: [http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/](http://www.innovateafitc.com.s3-website-us-east-1.amazonaws.com/)

Travis CI: [https://travis-ci.com/innovateafitc/website-innovateAFITC](https://travis-ci.com/innovateafitc/website-innovateAFITC)

