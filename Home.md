This repo is based off of the default AWS Serverless Application Model which generates a starting template using `sam init` with the following changes:

- Removal of the obsolete/deprecated __init__.py files (which are empty). The use of these files is required _ONLY_ for `python2.x` (which is no longer supported by `pip`. Newer versions of `python` _DO NOT_ support implicit relative imports.
- HelloWorld is replaced with FunctionName
- Updated .gitignore (for AWS SAM artifacts / IntelliJ configuration)
- Usage guidance in the comments

AWS SAM facilitates local development/testing of Lambda functions prior to deployment to Cloud environments which greatly improves development cycles.
