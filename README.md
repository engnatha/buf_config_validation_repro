## Purpose

This repository is intended to show how to reproduce a config validation error
in `buf`. When the `ignore` section incorrectly tries to use glob syntax for
negation (i.e. an `!`) without surround in quotes, buf ignores everything and
presents to the user as though there is no validation issue.

### Reproduction Details

This repo contains three proto files.
* `src/demo_one/foo.proto` is a vendored file we _don't_ want to lint.
* `src/demo_one/bar.proto` is a file we _do_ want to lint. It has one error.
* `src/demo_two/foo.proto` is a file we _do_ want to lint. It has one error.

The `buf.yaml` file in the top level uses the `v1` config format to demonstrate
this error. The uncommented configuration attempts to ignore all of
`src/demo_one` except for `src/demo_one/bar.proto`.

In the current configuration, `bazel test //src/...` will show all lint test
rules as passing.

The configuration is susceptible to an issue where yaml syntax is silently
ignoring the entire repository. The `!` is used in yaml to specify a "tag" that
is used to denote the type. So the input is being interpreted as `<some tag
information> <path to exclude>`. Since only the tag is specified, the path is
empty and gets interpreted as `.`.

### Attempted Remedies

#### Quoting the entries

Instead of specifying `!src/demo_one/bar.proto`, we can wrap in quotes as
`"!src/demo_one/bar.proto"`. This gets us back to a working state where `bazel
test //src/...` shows the violations for `demo_two/foo.proto`, but it does not
pick up errors for `demo_one/bar.proto`.

#### V2 Configuration

In the v2 configuration (commented out in `buf.yaml`), the tool correctly
identifies that we are trying to exclude a path that does not belong to the
module. This causes all the tests to fail. Quoting it again complains that the
path attempting to ignore does not exist.

This does a much better job of identifying that general glob syntax is not
supported.
