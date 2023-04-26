![How To Contribute](https://github.com/simonmittag/j8a/blob/master/images/contribute.png)

Welcome to the getting started page for contributors! J8a is a high performing TLS reverse proxy written in golang. It is a software product in the making. We do need people to contribute and welcome feedback. Contributions can be anything, really. Feature ideas, bugfixes, help with specs or documentation. If you made it here, we'd definitely [like to hear from you](https://github.com/simonmittag/j8a/issues/new/choose). You may want to try [run the server locally](https://github.com/simonmittag/j8a/blob/master/ReadMe.Md) at this point in time.

## Background Reading
Implementing a proxy server requires knowledge of layer 3/4 network programming and internet standard specifications. You may find the below useful:

### IETF
* [RFC7230: Hypertext Transfer Protocol (HTTP/1.1): Message Syntax and Routing](https://tools.ietf.org/html/rfc7230)
* [RFC7231: Hypertext Transfer Protocol (HTTP/1.1): Semantics and Content](https://tools.ietf.org/html/rfc7231)
* [RFC7540: Hypertext Transfer Protocol Version 2 (HTTP/2)](https://datatracker.ietf.org/doc/html/rfc7540)
* [RFC7519: JSON Web Token (JWT)](https://tools.ietf.org/html/rfc7519)
* [RFC7518: JSON Web Algorithms (JWA)](https://tools.ietf.org/html/rfc7518)
* [RFC5208: Public-Key Cryptography Standards (PKCS) #8: Private-Key Information Syntax Specification Version 1.2](https://tools.ietf.org/html/rfc5208)
* [RFC8017: PKCS #1: RSA Cryptography Specifications Version 2.2](https://tools.ietf.org/html/rfc8017)
* [RFC1952: Gzip File Format Specification 4.3](https://tools.ietf.org/html/rfc1952)
* [RFC6455: The Websocket Protocol](https://tools.ietf.org/html/rfc6455)
* [RFC7692: Compression Extensions For Websocket](https://datatracker.ietf.org/doc/html/rfc7692)
* [RFC8555: Automatic Certificate Management Environment](https://datatracker.ietf.org/doc/html/rfc8555)
* [RFC9110: HTTP Semantics](https://datatracker.ietf.org/doc/html/rfc9110)
* [RFC952: DOD Internet Host Table Specification](https://datatracker.ietf.org/doc/html/rfc952)
* [RFC1123: Requirements For Internet Hosts](https://datatracker.ietf.org/doc/html/rfc1123)
* [RFC5890: Internationalized Domain Names for Applications (IDNA)](https://www.rfc-editor.org/rfc/rfc5890)

### Golang
* [Guide on HTTP timeouts by Filippo Valsorda](https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/)
* [Context cancellation in golang HTTP](https://ieftimov.com/post/make-resilient-golang-net-http-servers-using-timeouts-deadlines-context-cancellation/)
* [CA's in golang](https://shaneutt.com/blog/golang-ca-and-signed-cert-go/)
* [MaxBytesReader in golang](https://golang.org/pkg/net/http/#MaxBytesReader)

### Other
* [Overview of HTTP response codes](https://evertpot.com/)  

## Releases
J8a is production grade software since version 0.7. Have a look at [project milestones](https://github.com/simonmittag/j8a/milestones) to get a sense of upcoming features. The project does tag releases using git on the master branch with an update to the internal software version. Versioning of releases follows semantic versioning, i.e. `v0.7.5`

## Issues
We use Github issue tracking for all feature and bug requests. You can [create](https://github.com/simonmittag/j8a/issues/new/choose) issues which will be triaged by a team member. 

## Branching
J8a employs a simple feature branching model for the time being. New features are branched away from master onto a separate branch, named "nn" after their github issue number. Once development is complete, a Github pull request is issued. Note the version number of J8a should not be updated on feature branches. Circleci jobs should pass before a pull request is considered for merging. Feature branches should be deleted remotely after merging pull requests.

We understand that time is money and you may want to "show not tell" us about your feature proposal. Feel free to fork the  repository and raise a pull request against this one with your changes. We do ask that you [raise a ticket](https://github.com/simonmittag/j8a/issues/new/choose) to accompany your changes, detailing their intent. 

## Build&Test
We use CircleCi to build and test the project. The best place to start is the [config file](https://github.com/simonmittag/j8a/blob/master/.circleci/config.yml) and installing the cli to run locally
```bash
brew install circleci
```

### Unit Tests
We use golang unit tests for all methods wherever practicable and where no external system dependencies are present. Unit tests should not assume any external environment other than what may be found inside the committed artefacts within the project's GIT repository and on it's $GOPATH. Golang may execute unit tests in parallel, so please consider this before mutating global variables within test scope, especially when it comes to initialising your test environment. Test coverage of all server functions is monitored using [code climate](https://codeclimate.com/github/simonmittag/j8a).

Run unit tests locally
```bash
circleci local execute --job unit
```

### Integration Tests
J8a runs inside Docker for integration testing. These tests use golang's net package to hit the server with real payloads. J8a is a proxy and needs an upstream server to act as an intermediate for. In fact, it needs an [untrustworthy upstream server](https://github.com/simonmittag/mse6) so integration tests can tease out some of J8a's recovery features This is set-up with the integration workflow.

Use integration tests where unit tests do not work, i.e. you positively rely on an upstream server being present to test, i.e. a timeout scenario. Integration tests are not a replacement for unit tests, they complement unit tests.

Run integration tests locally (multiple targets see ./circleci/config.yml)
```bash
circleci local execute --job integrationConnection
```

### Performance Tests
One of J8a's design goals is to be a high performing server. J8a runs inside a Docker container for automated performance testing to produce longitudinal data upon code changes. This job is also launched via CircleCi, using [wrk](https://github.com/wg/wrk) to run real loads against a running instance. 

Run performance tests locally
```bash
circleci local execute --job localperformance
```