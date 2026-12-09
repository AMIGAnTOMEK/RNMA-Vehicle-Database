# RNMA Vehicle Database

Official distribution repository for RNMA DPF Monitor vehicle definitions.

Status: preparation; no downloadable database has been released yet.

## Distribution contract

Releases will contain version.json, version.json.sig and vehicles.zip. The ZIP contains vehicles.db (SQLite), compressed and AES-256 encrypted. The signed manifest specifies schema version, monotonically increasing data version, archive size and SHA-256. The app must verify the Ed25519 signature using its pinned public key before accepting a download, verify archive integrity, validate SQLite schema and replace its existing database atomically. Offline operation uses the last valid database. Updates require user consent.

No private signing keys, passwords, full VINs, ECU serial numbers, personal reports or proprietary diagnostic archives belong in this repository. Local user vehicle records remain separate from official definitions. Only reviewed, lawfully distributable general definitions will be published.

The Android application source and research seed remain in the private development repository. No build workflow is configured here.
