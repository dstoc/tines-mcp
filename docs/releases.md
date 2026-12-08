# Adapter image releases

Release Please maintains a reviewed Rust version/changelog PR on main. Merging
that PR creates a source tag and draft GitHub release. The release workflow
then publishes one `linux/amd64` image at `ghcr.io/dstoc/tines-mcp:X.Y.Z`.
It does not publish floating tags, CLI archives or a tunnel-client image.

## Normal release

1. Use conventional commit subjects on main, review the Release Please PR and
   merge it only after CI passes.
2. The same workflow checks that the release tag, draft, Cargo versions and
   workflow commit agree. It builds the locked Rust container and smoke tests
   the non-root process, HTTP 204 health endpoint and clean shutdown.
3. It requires successful enumeration of the existing GHCR package's active
   versions and refuses to push a version that already exists.
4. It pushes the tested image once, signs standard GitHub build provenance and
   verifies that provenance against the exact source commit. It pulls the
   digest anonymously and repeats the runtime check.
5. It uploads `image.txt` (the full digest-pinned reference) to the draft and
   publishes the draft last.

Keep the package public and grant the repository Actions access to it.
Release Please needs permission to create PRs. The workflow uses the ephemeral
`GITHUB_TOKEN`, not a PAT or Tines token. Only the release workflow should
write version tags, release assets and container versions; concurrency serializes
its own runs, not external writers. The package API check is not an atomic
registry write lock. GitHub release immutability can protect the source tag and
release assets, but does not make GHCR tags immutable.

## Failures

There is no automated recovery dispatch and the publisher will not run on an
Actions rerun. If a release fails, inspect its job log, draft and registry before
taking further action. A missing or inaccessible package is an error, not
authorization to create it; this workflow assumes the established package exists.
Do not overwrite, delete or retag an existing version or move a source tag.

If publication fails after the image has been pushed, a manual finalization
is appropriate only after verifying the exact draft, source, digest, signed
provenance, anonymous pull and runtime. Otherwise leave the draft unpublished
and release a new patch through Release Please. A version gap is acceptable.
If Release Please needs intervention to advance, review its next release PR
rather than recreating an old release. Never add missing attestations to an
unverified image merely to complete publication.

The historical v0.1.1 and v0.1.2 incidents, v0.1.3 evidence and recovery
procedures are preserved in [the previous release guide](https://github.com/dstoc/tines-mcp/blob/1a32c0b5e915fda2309aaf2fb9829a7650bf20ce/docs/releases.md).
This workflow does not attempt to recover or modify those versions.

## Deploy

Download `image.txt` from the published GitHub release and use the full
digest-pinned image reference in the README's Podman deployment commands.

```sh
podman pull --platform linux/amd64 "$(cat image.txt)"
```

For v0.1.3, use the digest in its original acceptance evidence asset instead.
Runtime acceptance checks liveness and clean shutdown, not Tines permissions
or tunnel connectivity.
