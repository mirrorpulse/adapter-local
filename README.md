# MirrorPulse Local Directory Adapter

Included with MirrorPulse. Supports [MirrorPulse](https://github.com/mirrorpulse/MirrorPulse/blob/develop/README.md) on supported Windows 11 releases from 24H2, x64 and ARM64. Keep the source outside the sync root. Test with disposable NTFS folders.

## Contribute a change

Use PowerShell 7, Git and the exact .NET SDK in `global.json`. Allow network access for the pinned SDK and dependencies. Open pull requests against `develop` with test results and synthetic reproduction steps.

```powershell
git clone -b develop https://github.com/mirrorpulse/adapter-local.git C:\local
Set-Location C:\local
pwsh ./eng/verify.ps1
```

[Release policy](docs/repository-policy.md) · [Support](https://github.com/mirrorpulse/adapter-local/issues) · [Private reports](https://github.com/mirrorpulse/MirrorPulse/security/advisories/new) · [License](LICENSE)

## Deployment

This is the official repository for the MirrorPulse Local Directory Adapter.

Each deployment syncs one local folder. Enter its full source path in the Adapter configuration form. MirrorPulse saves the setting and supplies it to the Worker when the deployment starts.

The Worker consumes the fixed, hash-verified `MirrorPulse.Adapter.Sdk` 1.0.0
release package. The Host supplies a `sourceDirectory` for each authorized root;
disabled roots stay offline without probing their source paths. File IDs,
pagination cursors, range reads, and uploads are scoped by the root key. A single
SDK reader handles control messages and bounded binary chunks, including upload
cancellation and immediate transfer lease cleanup.

The Worker supports listing, stat, range reads, conditional uploads, directory
creation, same-volume moves, file deletion, and empty-directory deletion. Moves
never replace existing destinations. The Worker does not recursively delete
unaccepted children. A Host may grant a private persistent state directory
separate from the source and transfer cache.

The [original directory admission work](docs/original-directory-effects.md)
binds a complete set of original Delete operations to a native transaction and
a durable receipt when the Host selects the atomic directory capabilities.
It requires a same-volume NTFS source and state grant with available original
volume history. A later occupant or an unowned child blocks the batch.

## Conditional mutation and recovery

Before a mutation, the Worker opens the source and its parent chain without
following reparse points and retains ordinary Windows sharing locks. Upload
replacement moves the exact accepted object into a temporary recovery name,
then publishes the complete candidate without overwriting a new destination.
If publication fails, rollback also refuses to overwrite competing content.
An interrupted replacement retains the original `.mp-recovery-<operation-id>`
file and returns `MutationOutcomeAmbiguous` with `recoveryRelativePath`; replay
is blocked until the Host or user resolves that copy. Successful operations
remove temporary copies immediately. `.mp-upload-` and `.mp-recovery-` names are
reserved and excluded from source enumeration.

These guards rely on ordinary Windows file sharing. They are not a filesystem
compare-and-swap primitive or a security sandbox against another privileged
process. Unsupported cross-volume moves and native operations are rejected.
Session replay receipts are bounded and kept in memory; after Worker restart,
the Host must reconcile an unacknowledged mutation rather than infer success.
When both peers select `local-durable-directory-move`, the Host can set
`durableDirectoryMove: true` on a directory `Move`. The Worker uses a same-volume
NTFS transaction to rename the container and commit its
receipt together. The Host supplies the original directory revision and requires
an absent target. An identical request can recover the receipt after a Worker
restart without inspecting the old source or target occupants. The receipt
accepts the container rename. Descendant content and revisions remain separate
from the move receipt. If the selected durable path cannot run, the Worker
returns an error before performing a non-transactional rename.

When both peers select `local-durable-directory-copy`, the Host can set
`durableDirectoryCopy: "start"` on `CreateDirectory` or `Upload` with an
absent-target precondition. The Worker reports eligible active roots in
`Connected.durableCopyRoots`. The Worker binds the operation ID to the original
root, path, kind, and complete upload bytes. The new target and immutable
acceptance commit together in a local NTFS transaction. The Worker state and
target must be on the same volume. With `durableDirectoryCopy: "resume"`, the
same request replays its committed revision or continues an authenticated
pending intent. A missing intent and receipt yield `MutationOutcomeAmbiguous`.
If both peers also select `local-durable-directory-copy-preparation`, the Host
can send `PrepareDirectoryCopy` with the original operation ID, target,
absent-target precondition, kind, and parent copy ID when required. Files also
require `length` and `contentSha256`. The Worker persists the intent
without changing the target and replies with `DirectoryCopyPrepared`. The Host
can then record its dispatch start and call the original mutation in `resume`
mode. Repeating preparation with the same request is safe across Worker restarts.
For a copied directory, `Stat.durableDirectoryCopyOperationId` verifies the
current directory against the original receipt even after child writes change
the revision. A child copy can supply `durableDirectoryCopyParentId` to require
that same parent under its publication guard. The Host independently verifies
target membership and file contents before source deletion.

Native contracts: [CreateFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew),
[file rename information](https://learn.microsoft.com/en-us/windows/win32/api/winbase/ns-winbase-file_rename_info),
and [handle-based mutation](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setfileinformationbyhandle).

Run `pwsh ./eng/verify.ps1` for locked restore, Release build, formatting, and
all 12 real Worker process tests against disposable source directories. Source
and pull request CI run this profile natively on x64 and ARM64, then verify the
signed self-contained payload; each job archives its test and runtime evidence.
The Worker references the fixed published SDK package rather than a source copy.
Provider release workflow migration is in progress; existing v1 releases remain
unchanged.

`eng/verify-release.ps1` builds one self-contained x64/ARM64 package, checks the
included runtime and notices, signs it with an ephemeral test key, then runs the
native signed Worker against all 12 Local conformance cases. Its environment has
no `dotnet` on `PATH`, an unavailable `DOTNET_ROOT`, and a checked `coreclr.dll`
module path inside the extracted package. This proves private runtime use without
altering the machine's installed runtimes. Test signing does not establish the
official publisher trust required by the protected release workflow.

Licensed under Apache-2.0. See [LICENSE](LICENSE).

## Release governance

The shared controller follows `adapter-template` 4b36f41. A reviewed and merged
same-repository `develop` to `main` pull request produces a stable `X.Y.Z` release;
exactly one `breaking`, `feature`, or `fix` label selects the increment. A manual
`develop` run can publish `X.Y.Z-preview.N` only with `publish=true` and exact
`PUBLISH` confirmation. Previews do not replace GitHub's latest stable release.
Existing tags and published assets are immutable.

Build has no signing credentials. The `adapter-signing` environment must restrict
execution to `main` and `develop`; the signing step alone receives organization
certificate secrets in memory. Stable publication requires the configured human
approval, including the restriction against self approval. Environment names in
YAML alone do not establish these protections.

Both native runners verify the same frozen signed package and hash. The release
gate uses the Local filesystem profile, then production installation, catalog,
Host configuration, Worker operations and CfSharp demand-provider checks at
MirrorPulse 696d9d7f. Actual
publication candidates must pass the product's official publisher trust anchor;
dry runs use an explicitly disposable test key and do not publish a tag or release.
The package is not rebuilt after signing or approval.

`eng/adapter-sdk.lock.json` pins the SDK 1.0.0 NuGet package from its
GitHub release. `eng/sdk-conformance.lock.json` pins the specification and native
conformance assets from the same source and verifies their lengths and hashes.
That SDK runner implements a memory-source profile; the Local profile is built
against the fixed SDK and exercises real disposable filesystem sources instead.
No latest SDK source checkout or unpublished SDK rebuild participates in this gate.

Run `pwsh ./eng/verify.ps1` and `pwsh ./eng/verify-release.ps1` for source and
signed payload checks. Existing v1 releases remain unchanged; release evidence
records the selected version, source SHA, payload hash, native runtime and trust
mode so a tested preview cannot be confused with an older stable package.

The [original-directory boundary review](docs/original-directory-effects.md)
records the isolated native qualification that preceded the negotiated atomic
deletion path.
