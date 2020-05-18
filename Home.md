# How To Contribute
![How To Contribute](https://github.com/simonmittag/jabba/blob/master/images/how_we_develop.png)

Welcome to the Jabba getting started page for contributors! You are reading the first draft of this document. We do need people to contribute and welcome feedback. If you made it here, we'd definitely [like to hear from you](https://github.com/simonmittag/jabba/issues/new/choose). This isn't an installation guide, and if you are not sure you're probably looking for the [readme](https://github.com/simonmittag/jabba/blob/master/ReadMe.Md) instead. 

## Releases
Jabba hasn't seen a public release and it is early days. Expect things to change quickly.

## Issues
Jabba uses Github issue tracking for all feature and bug requests. You can [create](https://github.com/simonmittag/jabba/issues/new/choose) issues which will be triaged by a team member. Currently that's the project maintainer and he's going to be delighted if you would like to assist.

## Branching
Feature branching. Developers push to private branches and raise pull requests to master. If you want to raise a pull request as a non-project member, please fork the repository.

## Build&Test
CircleCi builds the project. The best place to start is the [config file](https://github.com/simonmittag/jabba/blob/master/.circleci/config.yml) and installing the cli to run locally
>brew install circleci

### Unit Tests
Simply a wrapper around golang built-in unit tests. We use unit tests to cover internal server functions. There is no state and no external dependencies as in no running Jabba instance or upstream servers. Do not assume anything is available other than what you find on $GOPATH. Unit tests are the basis for code coverage.
> circleci local execute --job unit

### Integration Tests
Jabba runs inside Docker for integration testing. These tests use golang's net package to hit the server with real payloads. Jabba is a proxy and needs an upstream server to act as an intermediate for. In fact, it needs an [untrustworthy upstream server](https://github.com/simonmittag/mse6) so we can integration test some of Jabba's recovery features This is set-up with the integration workflow:
> circleci local execute --job integration

### Performance Tests
Jabba runs inside a similar Docker container for performance testing. CircleCi then launches [wrk](https://github.com/wg/wrk) to run real loads against a running instance. Jabba needs to be fast so this runs on every commit.
> circleci local execute --job performance