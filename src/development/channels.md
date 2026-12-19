# Release Channels

A TeamSBC release channel connects a set of packages, the images built from them, and the updates those images receive. **Use `main` for current downloads.** It is the only active channel and tracks Fedora 46.

| Channel | Status | Fedora base |
| --- | --- | --- |
| `main` | Active | Fedora 46 |
| `next` | Planned | To be decided |

Each channel tracks one Fedora major at a time. A channel can move to a newer major while keeping its name. For example, in the image version `46.20261010.0`, `46` identifies the Fedora base. The version alone does not tell you which channel published the image.

## How branches fit together

A release channel uses matching Git branches in two repositories. For `main`, the [packages branch](https://github.com/teamsbc/packages/tree/main) supplies the RPMs and the [artifacts branch](https://github.com/teamsbc/artifacts/tree/main) defines the images. A development branch in either repository does not establish a release channel on its own.

The image definitions explicitly select the [package repositories](./packages.md#repository-layout-and-signing) used during a build. On a running Makalu system, the transfer files supplied by `teamsbc-config` determine where the system looks for updates and extensions. Changing a Git branch does not redirect an installed system.

For example, an aarch64 Makalu VM on `main` uses these paths at different stages:

| Purpose | Host | Path |
| --- | --- | --- |
| Common RPMs during image construction | `packages.teamsbc.net` | `main/aarch64/common/` |
| Disk image downloads | `artifacts.teamsbc.net` | `main/aarch64/teamsbc-makalu-virt/` |
| UKI and partition updates | `updates.teamsbc.net` | `main/aarch64/teamsbc-makalu-virt/` |
| System extensions | `extensions.teamsbc.net` | `main/aarch64/teamsbc-makalu-virt/` |

The package URL stays the same when a channel advances to a new Fedora major. Coordinate the package and image builds so that an image never mixes packages from two Fedora releases.

## Coordinating a channel change

Maintainers should treat the two branches as one release decision. **Publish packages first, then build images.** The workflows run independently, so merging both changes at the same time can start an image build against incomplete repositories.

1. **Prepare both branches.** Agree on the channel name and Fedora major. Check the CI container tags, Fedora repositories and signing keys, pinned source RPMs, image definitions and local build defaults. Record the previous working revisions and preserve the package inputs needed for recovery.
2. **Control publication.** Let running jobs finish and pause automatic publication for the affected channel, including scheduled image builds. Account for push triggers before merging. Keep image publication paused until the package checks pass.
3. **Replace the package set.** When changing Fedora majors, use the manual package workflow with **Rebuild repositories without retaining old packages**. An ordinary manual rebuild can still merge old metadata. Check for retired repositories separately. Verify signatures and repository contents for both architectures, including firmware on aarch64.
4. **Verify the images.** Point the matching artifacts branch at the verified package paths. Generate manifests for both architectures and check the selected RPM sources. Test a fresh boot, an update from the previous release, extension compatibility and rollback before publishing to users.
5. **Resume publication.** Publish the matching [artifacts](./artifacts.md), updates and extensions. Verify their signed checksums and confirm that a test system discovers the intended version with [updatectl](../maintenance/makalu/updating.md#checking-for-updates). Resume automatic builds after those checks pass.

If package or image verification fails, keep image publication paused. Restore the previous package set and matching image definitions together, then verify the manifests again. Once devices have installed a published update, reverting Git commits alone cannot roll those devices back.

## Adding another channel

Before activating a channel such as `next`, create matching branches and configure their build triggers and schedules. Give the new channel its own package and artifact paths. The current Makalu transfer files point to `main`. Update them for the new channel and verify the UKI, partition and extension URLs in a test image. A `next` image that still follows `main` would receive updates from the wrong channel.
