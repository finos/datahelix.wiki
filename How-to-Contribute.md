# Contributing to Code
There are many ways to contribute to the DataHelix project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the [issues list](https://github.com/ScottLogic/datahelix/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+).

## Build and Run

If you want to understand how the project works or want to debug an issue, you'll want to get the source, build it, and run locally.

### Getting the sources

```
git clone https://github.com/ScottLogic/datahelix.git
```

### Prerequisites
- Java v1.8
- IntelliJ or other Java IDE capable of running JUnit tests

### Build
- Open the repository in your IDE, or run `gradle :generator:clean :generator:fatJar`
- See the [migrating from Maven instructions](https://github.com/ScottLogic/datahelix/wiki/Release-Process#migrating-from-maven-to-gradle) if you are migrating up from a pre-Gradle version (v0.1.2 - Beta 3)

### Run
- `generate -w=reductive --no-partition "<repository-root>\examples\actor-names\profile.json" "test-profile.csv"`

### Automated Testing
- You can run all JUnit tests which will also run all the cucumber tests

## Work Branches
You should create a personal fork and create feature branches there when you need them.

## Pull Requests
Before we can accept a pull request from you, you'll need to sign a [[Contributor License Agreement (CLA)|Contributor-License-Agreement]]. It is an automated process and you only need to do it once.

To enable us to quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions). Never merge multiple requests in one unless they have the same root cause. Be sure to follow our [[Contributing Guidelines]] and keep code changes as small as possible. Avoid pure formatting changes to code that has not been modified otherwise. Pull requests should contain tests whenever possible.

### Where to Contribute
Check out the [full issues list](https://github.com/ScottLogic/datahelix/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+) for a list of all potential areas for contributions. Note that just because an issue exists in the repository does not mean we will accept a contribution for it. There are several reasons we may not accept a pull request like:

* Performance 
* User experience 
* Architectural

To improve the chances to get a pull request merged you should select an issue that is labelled with the [`help-wanted`](https://github.com/ScottLogic/datahelix/labels/help-wanted) or [`bug`](https://github.com/ScottLogic/datahelix/labels/bug) labels. If the issue you want to work on is not labelled with `help-wanted` or `bug`, you can start a conversation with the issue owner asking whether an external contribution will be considered.

## Suggestions
We're also interested in your feedback for the future of the DataHelix. You can submit a suggestion or feature request through the issue tracker. Please include as much information as possible to help define this clearly.

## Discussion Etiquette

In order to keep the conversation clear and transparent, please limit discussion to English and keep things on topic with the issue. Be considerate to others and try to be courteous and professional at all times.