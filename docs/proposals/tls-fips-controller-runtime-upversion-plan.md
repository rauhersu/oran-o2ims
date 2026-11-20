<!--
SPDX-FileCopyrightText: Red Hat

SPDX-License-Identifier: Apache-2.0
-->

# TLS group FIPS follow-up after controller-runtime-common

This is an implementation plan for `oran-o2ims` after
`openshift/controller-runtime-common` merges FIPS-aware group handling in
`NewTLSConfigFromProfile`. It is not an instruction to modify the vendored
controller-runtime-common source. The agent implementing this plan should use
the then-current upstream commit and recheck the repository before editing.

## Outcome and scope

- Adopt the upstream Go TLS profile change by updating dependencies and
  vendoring them. Call sites that already use `NewTLSConfigFromProfile` should
  use the upstream behavior without local copies of its filtering logic.
- Independently prevent PostgreSQL 18 from receiving non-approved
  `ssl_groups` on FIPS-enabled OpenShift clusters while retaining the full
  profile group list on non-FIPS clusters.
- Make the effective PostgreSQL configuration trigger a pod rollout, including
  when only the filtering code or FIPS decision changes.
- Verify the actual Go runtime mode. The upstream function filters only when
  `library-go`'s `IsFIPSEnabled()` returns true; a FIPS-enabled host alone does
  not establish that condition for this repository's Go binary.

The PostgreSQL change is necessary even after the upstream fix because
`createDatabase` builds `postgresql.conf` directly. The upstream function only
configures Go's `tls.Config`.

## Baseline to inspect at implementation time

| Area | Current location and behavior |
| --- | --- |
| Dependency pins | `go.mod` directly requires both `controller-runtime-common` and `library-go`; `vendor/modules.txt` reflects the older versions. |
| Go profile conversion | `internal/controllers/utils/tls_profile.go` calls `tlspkg.NewTLSConfigFromProfile` through `NewTLSConfiguratorFromProfile`. Manager TLS, hardware-manager TLS, and profile-driven service TLS use that wrapper. |
| PostgreSQL profile conversion | `internal/controllers/inventory_controller_postgres.go` parses `t.tlsGroups`, calls `TLSGroupsToPostgres`, and appends `ssl_groups` only for a nonempty result. |
| PostgreSQL group names | `TLSGroupsToPostgres` in `internal/controllers/utils/tls_profile.go` maps `secp256r1` to OpenSSL's `prime256v1`; it accepts a group when Go recognizes it, which does not prove the PostgreSQL image supports it. |
| FIPS detection | The `Dockerfile` builds with stock Go 1.26 and `CGO_ENABLED=0`. No `GOFIPS140` or `GODEBUG=fips140=...` setting appears in this repository. |
| Rollout | `TLSProfileHash` hashes the unfiltered profile. The PostgreSQL Deployment uses that hash as a pod annotation, so changing the filtering code alone does not change the annotation. |
| Tests | `internal/controllers/inventory_controller_test.go` tests generated PostgreSQL configuration and rollouts. `internal/controllers/utils/tls_profile_test.go` tests Go curve mapping and PostgreSQL name conversion. |

PostgreSQL 18 defaults `ssl_groups` to `X25519:prime256v1` when the setting
is omitted. Therefore an empty FIPS-filtered list must not fall through to the
current omission path. See the
[PostgreSQL 18 SSL settings](https://www.postgresql.org/docs/18/runtime-config-connection.html).

## 1. Confirm the upstream dependency and refresh the branch

1. Compare this branch with the latest `upstream/main` and bring it up to date
   before implementation. Keep unrelated local work out of the change.
2. Inspect the merged `controller-runtime-common` commit on the branch this
   project will consume. Confirm that it depends on a `library-go` revision
   containing `IsFIPSEnabled` and `FIPSApprovedTLSGroups`, filters before
   assigning `CurvePreferences`, and has tests for FIPS and non-FIPS modes.
   Check its behavior when filtering leaves no groups and whether it preserves
   reporting of genuinely unknown groups. Do not infer those details from the
   issue's illustrative code.
3. Record the exact controller-runtime-common and library-go commits in the
   implementing PR. Use a compatible OpenShift release branch if the upstream
   fix was backported there; do not assume a `main` commit is appropriate for
   every release branch.
4. Update the direct requirements for both modules in `go.mod`, then update
   `go.sum` and `vendor/` with the repository's Go version. Confirm the selected
   library-go version with `go list -m` and `vendor/modules.txt`; Go's module
   selection can differ from a single `go.mod` line. Inspect the dependency
   diff for unrelated major upgrades or API changes.
5. Build from vendored dependencies and verify that no local patch under
   `vendor/github.com/openshift/controller-runtime-common` or
   `vendor/github.com/openshift/library-go` is needed. Do not edit vendor
   source manually.

## 2. Add an explicit host FIPS decision for PostgreSQL

Do not gate PostgreSQL group filtering on `libgocrypto.IsFIPSEnabled()`:
that reports the **Go process** mode, while the managed PostgreSQL process
uses OpenSSL in a separate RHEL container. On RHEL, the host flag at
`/proc/sys/crypto/fips_enabled` is the input to system FIPS enforcement; see
[RHEL 9 security hardening](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/security_hardening/index).

1. Add a small host-FIPS reader in `internal/controllers/utils` that reads
   `/proc/sys/crypto/fips_enabled`, trims whitespace, accepts only `0` and
   `1`, and returns `(bool, error)`. Make its input injectable so unit tests
   cover both values, unreadable input, and malformed input. Do not treat a
   read or parse error as non-FIPS: that would silently emit unsafe groups.
2. Read the flag once during controller-manager startup in
   `internal/cmd/operator/start_controller_manager.go`. Log the decision with
   a typed, context-aware slog attribute. Propagate the boolean through
   `controllers.Reconciler` to `reconcilerTask`; use it only for the PostgreSQL
   path unless the Go runtime check in step 4 shows that an additional Go
   policy bridge is necessary. Fail startup with a clear error if the flag
   cannot be read on a supported OpenShift host.
3. Confirm in an actual FIPS test cluster that the operator pod sees `1` and
   the PostgreSQL image runs with OpenSSL FIPS active. If these disagree,
   move the policy decision to a signal from the PostgreSQL container before
   shipping; the Go runtime flag is still not a substitute.

## 3. Generate FIPS-safe PostgreSQL groups and roll the pod

Keep the conversion to OpenSSL names in the existing
`TLSGroupsToPostgres` utility. In `createDatabase`, parse the original
profile groups once, then apply this decision table:

| Host FIPS | Original groups | Required `ssl_groups` behavior |
| --- | --- | --- |
| No | Empty | Omit the setting, preserving current PostgreSQL defaults. |
| No | Nonempty | Preserve the existing conversion and order, including X25519 and supported hybrid groups. |
| Yes | Empty or unspecified | Explicitly set `prime256v1:secp384r1` as a safe default; do not inherit PostgreSQL's X25519 default. |
| Yes | At least one approved P-curve | Apply `libgocrypto.FIPSApprovedTLSGroups`, then `TLSGroupsToPostgres`; preserve the surviving profile order. |
| Yes | Nonempty, no approved P-curve | Return a descriptive reconciliation error before creating an invalid or misleading PostgreSQL configuration. Do not omit `ssl_groups` or silently broaden the custom profile. |

The FIPS allowlist is the library-go policy, currently P-256, P-384, and
P-521. The explicit default above is for a profile that specified no group
preference; it is not a fallback for an explicit list with no approved group.
Keep non-FIPS behavior unchanged. If the new library-go revision changes the
allowlist, validate the output against the actual PostgreSQL image.

After assembling the full `postgresql.conf`, compute a stable digest of its
content and add it as a new annotation on the PostgreSQL pod template in
`deployPostgresServer`. Keep the existing `tls-profile-hash` annotation for
profile-change visibility. The new digest must change for a code-only change
to effective configuration and remain stable across identical reconciles.
This ensures the already-created PostgreSQL pod starts with the corrected
configuration. `createDatabase` currently builds the ConfigMap before calling
`deployPostgresServer`, so the digest can be passed through the reconciler
task or a function argument without rereading the ConfigMap.

Audit the other generated PostgreSQL TLS settings under the same FIPS image.
The current fixed `ssl_tls13_ciphers` value contains ChaCha20, and the
profile-derived TLS 1.2 list can contain it too. Verify the FIPS image's
startup and negotiated ciphers; if OpenSSL rejects or advertises a
non-approved suite, add the necessary FIPS-specific cipher filtering with
focused tests in this change. A successful group conversion alone does not
establish complete PostgreSQL TLS compatibility.

## 4. Verify whether upstream Go filtering actually engages

The upstream condition is `crypto/fips140.Enabled()` inside the **running Go
binary**. The current stock-Go, `CGO_ENABLED=0` build does not establish
that this mode is enabled on an OpenShift FIPS host. Go documents that its
runtime FIPS mode defaults off unless selected at build or runtime; see
[Go FIPS 140-3 mode](https://go.dev/doc/security/fips140).

1. Test the built operator image and each Go operand image on a FIPS-enabled
   cluster, rather than relying on the build host's mode. Establish the value
   of `libgocrypto.IsFIPSEnabled()` at process startup and scan the offered
   TLS groups on profile-driven endpoints. Verify the same on a non-FIPS
   cluster. `GODEBUG=fips140=on` in a unit test only exercises a test process;
   it does not prove the deployed image's mode.
2. If the deployed Go processes report FIPS mode, rely on the upstream
   `NewTLSConfigFromProfile` filtering. Keep the original profile group list
   in environment variables; each process applies its own runtime policy.
3. If they do **not** report FIPS mode on a FIPS host, the upstream change will
   not filter this repository's Go TLS configs. Do not claim Go group
   compliance from the dependency bump alone. Add a host-FIPS policy bridge
   in this repository's `NewTLSConfiguratorFromProfile` wrapper. Resolve the
   host flag in each Go process, filter a copy of `profile.Groups` with
   `libgocrypto.FIPSApprovedTLSGroups` when the flag is true, and then call
   the upstream function. Make configuration creation return an error if the
   host flag cannot be read or if an explicit group list has no surviving
   FIPS group; the current wrapper's function-only return type must change
   to propagate that error. Update the manager and hardware-manager `TLSOpts`
   setup, `NewInboundTLSConfig`, `NewOutboundTLSConfig`,
   `NewOutboundMTLSConfig`, and their `GetDefaultTLSConfig`/server wrappers
   and tests. Preserve the original profile for hashing and configuration
   propagation. The extra filtering is idempotent if the Go runtime later
   enters FIPS mode.
4. Treat use of a certified Go cryptographic module and activation of native
   Go FIPS mode as a separate build/compliance decision. Do not silently set
   `GODEBUG=fips140=on` or claim full FIPS certification merely to make this
   TLS-group test pass. Record that decision and its owner before release.

Also re-scan direct `tls.Config` constructors outside the shared wrapper.
The current Cincinnati and seed-generation preflight configs do not set
`CurvePreferences`; any new direct group assignment must be covered or moved
through the shared profile path.

## 5. Tests, documentation, and release checks

Add focused tests in the same change as the implementation:

- In `internal/controllers/utils/tls_profile_test.go`, verify the updated
  upstream configurator's expected curve list in a normal test process and a
  subprocess started with Go FIPS mode enabled. Do not use `t.Setenv` to try
  to switch FIPS mode after process startup. If step 4 adds a local policy
  bridge, cover host-FIPS true and false independently of Go runtime mode.
- Test the host-FIPS reader with `0`, `1`, whitespace, missing/unreadable
  input, and malformed input.
- In `internal/controllers/inventory_controller_test.go`, cover every row of
  the PostgreSQL decision table. Assert exact `ssl_groups` text, unchanged
  non-FIPS output, a reconciliation error for an explicit all-excluded list,
  and no unsafe ConfigMap/Deployment update on that error.
- Assert that the PostgreSQL content-hash annotation changes when the
  effective configuration changes, stays unchanged on an identical
  reconcile, and differs between FIPS and non-FIPS output for the same raw
  profile. Continue checking the existing profile-hash annotation.
- Exercise the PostgreSQL 18 image on a FIPS-enabled OpenShift cluster:
  inspect generated `postgresql.conf`, confirm the pod starts and remains
  ready, perform a TLS connection, and scan offered groups and ciphers.
  Repeat on a non-FIPS cluster to confirm X25519/ML-KEM remains available
  where the configured profile and image support it. Test a code-only
  upgrade with the same profile to verify a PostgreSQL rollout occurs.

Update `docs/dev/tls-configuration.md` so its architecture, scanner commands,
and example results distinguish FIPS from non-FIPS clusters. Its current
default-profile results and PQC claims describe the non-FIPS path. Document
the PostgreSQL safe default for an unspecified group list and the error for
an explicit list with no approved group. Do not update generated API or RBAC
files unless the implementation actually changes those inputs.

Run the required checks before committing or submitting a PR:

```bash
go mod verify
git diff --check
make markdownlint
make lint
make ci-job
make test-e2e
```

`make ci-job` includes dependency update and bundle cleanliness checks;
inspect its resulting diff and resolve any generated or vendor drift.
For a PR that changes controller behavior, also run the on-demand TLS scan
described in `docs/dev/tls-configuration.md` (`/test install-bundle-tls-scan`)
and a FIPS-enabled cluster test, since the standard scan environment may not
exercise FIPS mode. Use `git commit -s` for DCO and add an `Assisted-By` or
`Co-Authored-By` trailer as required by `AGENTS.md`.

## Completion criteria

- The selected and vendored controller-runtime-common version contains the
  merged upstream filter; the selected library-go version contains its FIPS
  helpers; builds and tests use those versions.
- The Go group behavior is verified for the actual deployed FIPS and
  non-FIPS images. Any false Go-runtime FIPS result is handled by the local
  policy bridge, with the broader Go module compliance decision recorded.
- PostgreSQL's generated `ssl_groups` contains only approved P-curves on a
  FIPS host, never falls back to its X25519 default, and preserves configured
  non-FIPS groups. An explicit all-excluded custom list yields a visible
  reconciliation error.
- A change to effective PostgreSQL configuration rolls its pod, including
  an upgrade that changes filtering without changing the cluster profile.
- Focused tests, repository lint/CI checks, FIPS and non-FIPS cluster
  validation, and the TLS documentation all agree with the final behavior.
