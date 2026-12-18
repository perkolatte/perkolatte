### Hi, I'm Ian 👋

IT systems engineer in San Francisco. 10+ years running IT at fast-growing tech companies (most recently Fin/Intercom and Postman), with identity and devices managed as code and repeat work automated.

**Work:** Okta (Terraform, SCIM, MFA policy) · Jamf Pro and Intune · Tines and Slack automation · Intercom Fin AI agent · Google Workspace · SOC 2 evidence and access reviews

#### Projects
- **[okta-tf-import](https://github.com/perkolatte/okta-tf-import):** brings an existing Okta org under Terraform: import blocks for 70+ resource types, cleanup of the generated config, and a scheduled drift check that flags objects created outside Terraform. On PyPI (`pip install okta-tf-import`). Tested end to end against a live org: 102 objects imported with no hand edits, zero-diff second plan.
- **[ade-doctor](https://github.com/perkolatte/ade-doctor):** finds Apple devices that will fail zero-touch enrollment by cross-checking Apple Business assignments against the MDM (Fleet first). Reports unassigned devices, devices the MDM never picked up, enrollment profile errors and expiring tokens. On PyPI (`pip install ade-doctor`; try `ade-doctor --demo`).

**Open source:** I fix bugs in the tools IT teams rely on.

#### Merged
- **Snipe-IT:** [Apple release dates from appledb.dev](https://github.com/grokability/snipe-it/pull/20148), [model matching on sync](https://github.com/grokability/snipe-it/pull/20154), [DB_DUMP_SKIP_SSL](https://github.com/grokability/snipe-it/pull/20156), [API QR URL](https://github.com/grokability/snipe-it/pull/20157), [DB_DUMP_SINGLE_TRANSACTION](https://github.com/grokability/snipe-it/pull/20166)
- **Fleet:** [return to the host list you came from after deleting a host](https://github.com/fleetdm/fleet/pull/59777), [zero-touch (ADE) devices no longer stall in Setup Assistant on dropped enrollment commands](https://github.com/fleetdm/fleet/pull/60626), [Linux disk encryption key escrow without MDM](https://github.com/fleetdm/fleet/pull/61961)
- **Installomator:** [15 merged label fixes](https://github.com/Installomator/Installomator/pulls?q=is%3Apr+is%3Amerged+author%3Aperkolatte)
- **Mac security and compliance:** [NIST mSCP #878](https://github.com/usnistgov/macos_security/pull/878), [Maester #2858](https://github.com/maester365/maester/pull/2858), [JamfUploader #429](https://github.com/grahampugh/jamf-upload/pull/429), [Baseline #135](https://github.com/SecondSonConsulting/Baseline/pull/135)
- **Ansible community.general:** [ldap_search scope docs](https://github.com/ansible-collections/community.general/pull/13349)

#### In review
- **Identity:** Okta Terraform provider ([#3040](https://github.com/okta/terraform-provider-okta/pull/3040), [#3041](https://github.com/okta/terraform-provider-okta/pull/3041), [#3042](https://github.com/okta/terraform-provider-okta/pull/3042), [#3050](https://github.com/okta/terraform-provider-okta/pull/3050), [#3057](https://github.com/okta/terraform-provider-okta/pull/3057)), Okta Go SDK ([#619](https://github.com/okta/okta-sdk-golang/pull/619), [#620](https://github.com/okta/okta-sdk-golang/pull/620)), [authentik #28087](https://github.com/goauthentik/authentik/pull/28087), [Ansible microsoft.ad](https://github.com/ansible-collections/microsoft.ad/pulls?q=author%3Aperkolatte)
- **Mac and device management:** [Jamf Pro Terraform provider #1237](https://github.com/deploymenttheory/terraform-provider-jamfpro/pull/1237), [IntuneCD #275](https://github.com/almenscorner/IntuneCD/pull/275)
- **Compliance:** [NIST macOS Security Compliance Project](https://github.com/usnistgov/macos_security/pulls?q=author%3Aperkolatte), [Prowler: SOC 2 for Okta](https://github.com/prowler-cloud/prowler/pull/13545)

[LinkedIn](https://www.linkedin.com/in/perkolatte/)
