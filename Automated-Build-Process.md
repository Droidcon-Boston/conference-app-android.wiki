Automated build is being run on CircleCi
- https://circleci.com/gh/Droidcon-Boston

Build is configured via `.circleci/config.yml`
- https://github.com/Droidcon-Boston/conference-app-android/blob/ne/ci/.circleci/config.yml

Build is triggered on each commit

Static analysis checks must pass for the build to succeed.  This will help keep the code following common style and coding standards.  Which commands are run during each build?
- ktlintCheck
- detekt
- lint

Tests must pass for the build to succeed.  Which test commands are run during each build?
- test

We are using the novoda static analysis gradle plugin to help the static analysis setup process
- https://github.com/novoda/gradle-static-analysis-plugin


