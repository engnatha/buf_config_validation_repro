load("@rules_buf//buf:defs.bzl", "buf_lint_test")
load("@rules_proto//proto:defs.bzl", "proto_library")

proto_library(
    name = "foo_proto",
    srcs = ["foo.proto"],
)

proto_library(
    name = "bar_proto",
    srcs = ["bar.proto"],
)

buf_lint_test(
    name = "foo_test",
    config = "//:buf.yaml",
    targets = [":foo_proto"]
)

buf_lint_test(
    name = "bar_test",
    config = "//:buf.yaml",
    targets = [":bar_proto"]
)