![How To Contribute](https://github.com/simonmittag/jabba/blob/master/images/contribute.png)

Welcome to the Jabba getting started page for contributors! You are reading the first draft of this document. We do need people to contribute and welcome feedback. Contributions can be anything, really. Feature ideas, bugfixes, help with specs or documentation. If you made it here, we'd definitely [like to hear from you](https://github.com/simonmittag/jabba/issues/new/choose). This isn't an installation guide, and if you are not sure you're probably looking for the [readme](https://github.com/simonmittag/jabba/blob/master/ReadMe.Md) instead. 

## Releases
Jabba hasn't seen a public release and it is early days. Expect things to change quickly. For an overview of what needs to happen before a release will be carved out, have a look at [project milestones]. (https://github.com/simonmittag/jabba/milestones) Internal Alpha releases are tagged with git on the master branch with an update to the internal software version. Versioning of releases follows semantic versioning, i.e. `v0.3.1`

## Issues
Jabba uses Github issue tracking for all feature and bug requests. You can [create](https://github.com/simonmittag/jabba/issues/new/choose) issues which will be triaged by a team member. Currently Jabba is a one-man band, maintained by the owner of this github repository.

## Branching
Jabba employs a simple feature branching model until the time of public release. New features are branched away from master onto a separate branch, named "f-nn" after their github issue number. Once development is complete, a Github pull request is issued. Note the version number of Jabba should not be updated on feature branches. Circleci jobs should pass before a pull request is considered for merging. Feature branches should be deleted remotely after merging pull requests. 

## Build&Test
CircleCi builds the project. The best place to start is the [config file](https://github.com/simonmittag/jabba/blob/master/.circleci/config.yml) and installing the cli to run locally
```bash
brew install circleci
```

### Unit Tests
Simply a wrapper around golang built-in unit tests. The project makes use of unit tests to cover internal server functions. There is no state and no external dependencies as in no running Jabba instance or upstream servers. Do not assume anything is available other than what you find on $GOPATH. Unit tests are the basis for code coverage.
```bash
circleci local execute --job unit
```

### Integration Tests
Jabba runs inside Docker for integration testing. These tests use golang's net package to hit the server with real payloads. Jabba is a proxy and needs an upstream server to act as an intermediate for. In fact, it needs an [untrustworthy upstream server](https://github.com/simonmittag/mse6) so integration tests can tease out some of Jabba's recovery features This is set-up with the integration workflow:
```bash
circleci local execute --job integration
```

### Performance Tests
Jabba runs inside a similar Docker container for performance testing. CircleCi then launches [wrk](https://github.com/wg/wrk) to run real loads against a running instance. One of Jabba's design goals is speed, so this CirceCI workflow has been created from the ground up to accompany all upcoming development.
```bash
circleci local execute --job performance
```