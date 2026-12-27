# Atomic removal of an original directory tree

Use this capability only for a complete Delete plan negotiated by the Host
and the Worker. Each entry names an original operation and generation. The
last entry identifies the directory being removed. Ordinary file operations
cannot reuse an operation claimed by this transaction.

## Before starting

The Local Worker needs an existing absolute private state directory and an
authorized source on the same NTFS volume. Keep the directory outside the
source. If volume history, original identities or the transaction mechanism
are unavailable, preserve the tree and resolve the cause. Do not substitute
a fresh enumeration and recursive removal for the original plan.

## Admission, authorization and replay

1. The [backend](../src/MirrorPulse.Adapter.Local.Worker/LocalAtomicDirectoryBackend.cs)
   validates every operation and captures the original tree, parent evidence,
   request fingerprint and volume history. The returned SDK admission binds
   these observations to the instance and request.
2. The Host authorizes the manifest. Execution requires the retained admission.
   A different fingerprint or a replacement object stops the operation.
3. The native implementation commits the authorized effects and receipt in
   one transaction. The SDK receipt binds the operation IDs and generations
   to the transaction, admission, request and manifest.
4. After an interruption keep the private state intact. Reconcile the original
   operation with its receipt before scheduling any new work. A missing reply
   does not establish whether the change committed.

## Verify changes

Use a disposable Windows test account with NTFS storage. Run
`pwsh ./eng/verify.ps1` from the repository root. Review the configured-source,
namespace fence, volume history, authorization and process recovery tests under
[Worker tests](../tests/MirrorPulse.Adapter.Local.Worker.Tests). The Worker
project links the native transaction sources from the probe directory. The
standalone probe exercises disposable fixtures only.
