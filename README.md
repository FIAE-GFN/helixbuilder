# HELIX Studio V120.0.0 — Independent External Review

This public repository is the handoff location for independent review of HELIX Studio V120.0.0.

## Review package

- File: `HELIX-Studio-V120-review-package.zip`
- SHA-256: `04A1490456CD9232B3E0F64AA68574A6B310D6C287973CA8A757C13F420E2228`
- Contents: 53 release evidence artifacts, 202 source files with a hash manifest, release binaries, and review instructions.
- HELIX Studio's local manifest verifier reported PASS for all 258 listed source/evidence/release-manifest items. This checks hashes only; it is not an independent review or release approval.

## Signature details

- The setup executable and the main application executable are Authenticode-valid on the originating Windows host and have a DigiCert timestamp.
- Both use the self-issued signer certificate `CN=LERNWERK Local Code Signing` (thumbprint `582548B804ACCF14C5D7BE41493A067C761571E1`). Local trust on the build host does not establish a publicly trusted publisher identity.
- The application ZIP container is not Authenticode-signed. Its SHA-256 is listed in the release manifest. The main executable inside the ZIP matches the separately verified signed executable by SHA-256.
- Supplemental machine-readable reports: `HELIX-Studio-V120-authenticode-review.json` and `HELIX-Studio-V120-manifest-verification.json`.

## Requested review

Please independently assess the source snapshot and release evidence, verify the package hashes, review the installer and application ZIP, and report findings with severity and reproduction steps. Include reviewer identity/organization, date, exact package hash, scope, limitations, and an explicit PASS or FAIL conclusion.

The archive contains build/install logs and binaries that may reveal local build paths or publisher metadata. A high-confidence credential scan found no private key, cloud key, or access token; the private-key marker in one test is synthetic.

**Release status:** V120 remains BLOCKED until an independent reviewer completes and documents the review. No external review result is claimed by this repository.
