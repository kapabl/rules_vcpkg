# rules_vcpkg

A small Bazel module extension that turns a `vcpkg.json` manifest into an external
repository with usable C++ targets. The rule bootstraps vcpkg, installs the
requested triplet inside Bazel's external workspace, and exposes:

* `@<name>//:headers` — `cc_library` with the installed headers.
* `@<name>//:runtime_libs` — `cc_library` that adds `lib`/`lib64` archives and a
  deterministic linker response file.
* `@<name>//:gtest_main` — convenience target for legacy tests that expect gtest's
  `_main` entrypoints.

## Bzlmod usage

```python
bazel_dep(name = "rules_vcpkg", version = "0.1.0")

vcpkg = use_extension(
    "@rules_vcpkg//vcpkg:vcpkg_repository.bzl",
    "vcpkg_extension",
)
vcpkg.config(
    name = "vcpkg",
    manifest = "//:vcpkg.json",
    triplet = "x64-linux",
    vcpkg_commit = "365f6444ab40ee87c73c947b475b3a267b3cb77c",
)
use_repo(vcpkg, "vcpkg")
```

During development you can `local_path_override` the module to a checked-out copy
before publishing a git tag or pushing to the Bazel Central Registry.

## Notes for BCR submission

* The module is self-contained and does not depend on external repositories.
* The Starlark entrypoint lives at `//vcpkg:vcpkg_repository.bzl` with an empty
  `BUILD.bazel` package for loadable labels.
* Add your preferred `LICENSE` file before submitting upstream.
