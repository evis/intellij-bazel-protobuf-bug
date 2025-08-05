package(default_visibility = ["//visibility:public"])

load("@rules_proto//proto:defs.bzl", "proto_library")

proto_library(
    name = "example_proto",
    srcs = ["example.proto"],
    deps = [
        "@googleapis//google/rpc:status_proto",
        "@protobuf//:empty_proto",
    ],
)
