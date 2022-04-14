# Talisman
[Talisman](https://github.com/thoughtworks/talisman) aims to avoid the commit/push to a repository of secrets, like passwords and keys.

The proposal is to install Talisman to avoid _committing_ secrets. 

First set up `pre-commit`, then Talisman.

## Setup
[`pre-commit`](https://pre-commit.com/) is needed to manage multiple pre-commit hooks. It requires python and pip installed.

Run
```
pip install pre-commit
```
The configuration file for `pre-commit` is already in the project repo.

Run 
```
pre-commit install
```
in the repo directory.

The pre-commit hooks will be run before each commit. The first execution of the Talisman hook requires to have the Go language compiler installed.
