# IntelliJ IDEA + Bazel + Protobuf Bug Report

## Problem Description

When using IntelliJ IDEA with a Bazel + Protobuf project, there is an issue with importing `google/rpc/status.proto`.

### Symptoms:
1. Proto file compiles successfully via Bazel
2. In IntelliJ IDEA, the import `import "google/rpc/status.proto"` is highlighted in red
3. Cannot navigate to definition of `google.rpc.Status` (Cmd+Click doesn't work)
4. Auto-completion doesn't work for types from `google.rpc`

### Comparison (Working Case):
For comparison, `google.protobuf.Empty` works correctly:
- The import `import "google/protobuf/empty.proto"` is NOT highlighted in red
- Cmd+Click navigation works
- Auto-completion works as expected

This demonstrates that the issue is specific to googleapis imports, not protobuf imports in general.

### Reproduction Steps:

1. Open the project in IntelliJ IDEA
2. Ensure the Bazel plugin is installed and configured
3. Open the `example.proto` file
4. Try the following:
   - Cmd+Click on `google.rpc.Status` in line 14
   - Cmd+Click on `import "google/rpc/status.proto"` in line 6
   - Start typing `google.rpc.` to check auto-completion
   - Compare with `google.protobuf.Empty` which should work correctly

### Expected Behavior:
- Import should NOT be highlighted in red (like `google.protobuf.Empty`)
- Cmd+Click should navigate to type definition
- Auto-completion should work

### Actual Behavior:
- Import is highlighted in red
- Cmd+Click doesn't work
- Auto-completion doesn't work

## Verification Commands

```bash
# Verify that Bazel can build the project
bazel build //:example_proto
```
