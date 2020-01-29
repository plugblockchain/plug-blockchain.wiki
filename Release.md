### Checklist

- [ ] Check correct version is used for `VersionInfo` in `bin/node/cli/src/lib.rs`. Bump if necessary.
- [ ] Bump spec_ and impl_version for `RuntimeVersion` in `bin/node/runtime/src/lib.rs`.
- [ ] Update CHANGELOG.md
- [ ] Create a remote branch with the following naming pattern, where `X` denotes a number:
    - `X.X.X` for main release
    - `X.X.X-rcX` for release candidates
    - This should be the last step to trigger circleci to publish to docker hub