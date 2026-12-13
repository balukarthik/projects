# Projects

This repository contains two separate C projects:

- [`unique_machine_id`](unique_machine_id/) is a C project template. It includes an example app and Unity tests.
- [`UniqueMachineID`](UniqueMachineID/) is a C++ library project.

## Build the C template

Requirements: CMake and a C compiler. From the repository root:

```sh
cmake -S unique_machine_id -B build/unique_machine_id -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build/unique_machine_id
ctest --test-dir build/unique_machine_id --output-on-failure
```

The template's app and test targets are defined in `unique_machine_id/app` and `unique_machine_id/test`.
