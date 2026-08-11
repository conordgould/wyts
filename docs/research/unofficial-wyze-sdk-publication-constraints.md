# Publication, security, and responsible-use constraints for an unofficial Wyze TypeScript SDK

**Research date:** 2026-08-11  
**Issue:** [#4 — Establish publication, security, and responsible-use constraints](https://github.com/conordgould/wyts/issues/4)  
**Scope:** Public distribution of an unofficial TypeScript SDK that may use Wyze cloud APIs and reverse-engineered LAN protocols.

> This is engineering and publication risk research, not legal advice. Contract, copyright, anti-circumvention, computer-access, trademark, privacy, and export rules are fact- and jurisdiction-specific. Obtain qualified counsel before publishing cloud access or circumvention-derived functionality.

## Executive conclusion

The proposed cloud SDK is in direct tension with the ordinary Wyze Terms of Service. Those terms prohibit applications that interact with Wyze products or services without prior written consent, reverse engineering, scraping, bypassing access controls, commercial use, and disruptive or unintended use. Wyze separately documents API keys for third-party apps and two authentication endpoints, but that support article does not state that it overrides the Terms or grants a general license to undocumented APIs.

The lowest-risk publishable shape is therefore:

1. a local-first LAN interoperability library developed and tested only with owned devices and accounts, without access-control bypasses, copied Wyze code/assets, embedded keys, or surveillance-oriented features;
2. a narrowly bounded cloud authentication/client layer only after written Wyze authorization or an explicit, documented legal-risk decision informed by counsel;
3. user-supplied, revocable credentials that are never persisted or logged by default;
4. conservative rate limiting, no telemetry, prominent unofficial-status and privacy disclosures, coordinated vulnerability disclosure, and hardened registry releases; and
5. a release gate that can stop publication when terms, API behavior, safety assumptions, or maintainer capacity change.

An open-source license can license this project's original code. It cannot grant rights in Wyze code, trademarks, services, protocols, or data, and it cannot waive users' Wyze contracts or applicable law.

## Factual baseline

### Wyze terms and platform policy

The ordinary [Wyze Terms of Service](https://www.wyze.com/policies/terms-of-service) are effective **2025-08-29**. They apply when a person creates an account or accesses or uses Wyze products or services. Relevant provisions:

- Account holders must secure their accounts, promptly report suspected unauthorized access, and are responsible for activity by people to whom they give credentials (§2.B).
- Wyze may suspend or terminate access upon a violation or threatened violation of the Terms, a security threat, or other matter it believes warrants suspension (§2.C).
- Section 2.D prohibits unauthorized use of another account; allowing third-party service access except as permitted; commercial use; disruptive, overloading, or unintended use; reverse engineering or discovering source code; bypassing measures that limit access; scraping or data extraction; and developing or using non-Wyze applications that interact with products or services without prior written consent.
- Wyze may change products, services, and automatically installed software, and does not promise continued updates (§2.E). The Terms themselves can change with notice, with continued use constituting acceptance.
- Wyze marks, including `WYZE` and product names, may not be copied, imitated, or used without prior written permission (§6.B). Wyze also states that a reference by trade name does not imply endorsement.

Wyze's [European terms](https://www.wyze.com/pages/legal), effective **2026-06-11** for the EEA, Switzerland, and UK, contain substantially similar interaction and reverse-engineering restrictions, but qualify the latter with “except to the limited extent expressly authorized by statute.” The ordinary U.S.-facing terms contain no equivalent express qualification. Applicable terms vary by user location.

Wyze does provide a first-party support page, [Creating an API Key](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key), specifically for “Home Bridge or other third-party apps.” As accessed on 2026-08-11, it documents:

- one API key per user;
- a login endpoint and a refresh-token endpoint;
- a rate-limited login endpoint;
- a two-day access-token lifetime and a 30-day refresh-token lifetime; and
- an instruction not to repeatedly call login, but to use refresh tokens.

The page does not publish a complete API specification, acceptable-use grant, rate quota, compatibility commitment, or statement overriding §2.D of the Terms.

**Risk assessment, not a legal conclusion:** the API-key article is evidence that Wyze contemplates some third-party integration, but it should not be treated as blanket permission for undocumented cloud endpoints. Written permission is the cleanest way to resolve the conflict. Without it, cloud publication carries **high contract and account-availability risk**, even where the user supplies their own account and API key.

### Reverse engineering and interoperability

U.S. copyright law is more nuanced than “all reverse engineering is illegal”:

- [17 U.S.C. §1201(f)](https://uscode.house.gov/view.xhtml?edition=prelim&num=0&req=granuleid%3AUSC-prelim-title17-section1201) allows a person who lawfully obtained the right to use a program to circumvent an access control solely to identify otherwise-unavailable elements necessary for interoperability of an independently created program, to the extent the acts are noninfringing. Necessary means and acquired information may be shared only for interoperability and only where other law is not violated.
- The Copyright Office's [2024 ninth triennial proceeding](https://www.copyright.gov/1201/2024/) produced limited temporary exemptions effective from the final rule dated **2024-10-28**. These include specified good-faith security research and diagnosis/maintenance/repair classes, but they are not general permission to bypass any consumer-device control. An exemption to §1201 also does not erase contract, access, privacy, or other-law exposure.
- [Directive 2009/24/EC](https://eur-lex.europa.eu/eli/dir/2009/24/oj), dated **2009-04-23**, Article 6 permits indispensable decompilation for interoperability when performed by an authorized user, the information was not readily available, and the work is confined to necessary portions. The result cannot be used for another goal, unnecessarily shared, used to make a substantially similar program, or used to infringe copyright. National implementation and non-EU rules still matter.

[18 U.S.C. §1030](https://uscode.house.gov/view.xhtml?edition=prelim&req=granuleid%3AUSC-prelim-title18-section1030) prohibits specified unauthorized computer access. In [*Van Buren v. United States*, 593 U.S. 374 (2021)](https://www.supremecourt.gov/opinions/20pdf/593us2r42_n7ip.pdf), decided **2021-06-03**, the Supreme Court held that a user “exceeds authorized access” when obtaining information from areas of a computer—such as files, folders, or databases—that are off-limits, rather than merely using accessible information for an improper purpose. The opinion did not turn every terms breach into a CFAA offense, but it is not permission to defeat technical gates, reuse someone else's credentials, or access other users' devices or data.

**Risk assessment, not a legal conclusion:** clean-room LAN protocol observation on personally owned devices, without circumventing access controls, is materially lower risk than extracting app/firmware code, defeating cryptographic controls, or probing cloud resources. The interoperability exceptions are conditional defenses or permissions, not a universal safe harbor. Keep provenance notes showing lawful device/program access, what was observed, why each detail was necessary, and that no Wyze code or confidential material was copied.

### Privacy and credential sensitivity

The [Wyze Privacy Statement](https://www.wyze.com/policies/privacy-policy), effective **2026-05-19**, shows the sensitivity of data reachable through the ecosystem. Depending on device and settings, this can include device identifiers and event logs, images and video of people, facial/biometric data, precise or approximate location, health/body-composition data, contacts, calls, and SMS previews.

The FTC's [App Developers: Start with Security](https://www.ftc.gov/business-guidance/resources/app-developers-start-security) and [Protecting Personal Information](https://www.ftc.gov/business-guidance/resources/protecting-personal-information-guide-business-0) advise collecting and retaining only needed data, encrypting credentials and sensitive data in transit and storage, limiting access, securely disposing of unneeded data, and planning for incidents. These are guidance, not a complete statement of every applicable privacy law.

OWASP's [Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) treats access and refresh tokens as bearer secrets and recommends TLS, protected storage, short-lived access tokens, and secure rotation. Its [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html), accessed 2026-08-11, says passwords, access tokens, session identifiers, encryption keys, sensitive personal data, and connection strings should not be logged directly and should instead be removed, masked, sanitized, hashed, or encrypted where recording is necessary.

### Licensing and third-party rights

This repository had **no root license file on 2026-08-11**. The U.S. Copyright Office's [Copyright Basics, Circular 1](https://copyright.gov/circs/circ01.pdf) explains that copyright arises automatically when an original work is fixed. GitHub's [repository licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) states that, absent a license, default copyright applies and others generally may not reproduce, distribute, or create derivative works (apart from GitHub's site terms permitting viewing and forking).

For a permissive release, Apache-2.0 is a reasonable candidate because its [OSI-published text](https://opensource.org/license/apache-2-0) contains explicit copyright and patent grants plus patent-claim termination. MIT is shorter but has no express patent grant. This is a project-owner decision; confirm all contributors have granted the necessary rights before licensing.

The runtime dependency locked at research time, `@logtape/logtape@2.3.0`, declares an **MIT** license in its [npm registry metadata](https://registry.npmjs.org/@logtape%2Flogtape/2.3.0). That check is not a complete dependency or source-provenance audit. Re-run an automated and manual license review against the exact release tarball, including generated, copied, optional, and bundled material. Wyze's [open-source disclosures](https://support.wyze.com/hc/en-us/articles/360032399412-Open-Source-Software-Disclosure-for-Wyze-Labs-Products-and-Services) license identified third-party components under their respective licenses; they do not license Wyze's proprietary code or the service as a whole.

### npm registry and package identity

The [npm Open Source Terms](https://docs.npmjs.com/policies/open-source-terms/), last updated **2022-03-10**, prohibit content that violates law, third-party agreements, intellectual-property rights, or privacy; prohibit malware even when submitted for research; allow documented security-research tools; require the publisher to have disclosure rights; and give npm a hosting/distribution license. npm can remove content or suspend accounts. npm's [package-name guidance](https://docs.npmjs.com/package-name-guidelines/), last edited **2025-05-19**, says not to use another party's trademark and not to confuse users about authorship.

The USPTO's [trademark infringement overview](https://www.uspto.gov/trademarks/ive-been-sued) explains that source or sponsorship confusion is central to infringement analysis and that similarity, related goods, marketing context, actual confusion, intent, and mark strength may matter. This is highly fact-specific.

The [npm Dual-Use Content Policy](https://docs.npmjs.com/policies/dual-use/), last updated **2026-07-28**, permits legitimate security-relevant tools but requires declared dual-use packages to include:

- `"contentPolicy": { "class": "dual-use" }` in `package.json`;
- a root `DISCLOSURE` file in the published tarball; and
- 2FA enforcement at direct publication or promotion.

Direct OIDC trusted publishing is not allowed for declared dual-use packages; OIDC may stage them, followed by a 2FA-protected promotion. Once published, the declaration must persist unless npm Trust & Safety approves removal.

**Risk assessment, not a legal conclusion:** a client limited to ordinary device control is not obviously a security-research tool. If a release adds network scanning, credential extraction, access-control bypasses, exploit proofs, or similar offensive capability, treat npm's dual-use declaration as a pre-publication decision gate and ask npm Trust & Safety when classification is unclear.

## Required publication constraints

The following are engineering policy recommendations derived from the factual baseline.

### 1. Authorization and scope

- **Do not publish undocumented cloud endpoint support without either written Wyze authorization or a documented maintainer decision made after legal review.**
- Support only accounts and devices the user owns or is explicitly authorized to administer. Prohibit credential stuffing, account enumeration, cross-account access, surveillance, stalking, tenant/guest bypass, and access to another person's media.
- Do not ship code or instructions whose purpose is bypassing authentication, authorization, encryption, certificate validation, firmware signature checks, paywalls, or service limits.
- Keep LAN research clean-room: record owned test hardware/firmware, lawful access, packet-observation method, necessity for interoperability, and absence of copied code or confidential material.
- Never embed Wyze app secrets, shared API keys, private certificates, firmware blobs, copyrighted assets, captured user traffic, real identifiers, or production credentials in source, fixtures, examples, docs, issues, or packages.
- Do not claim that an open-source or statutory exception overrides the Wyze Terms. Document uncertainty and territorial differences.
- Before distribution, review applicable export-control and sanctions requirements for the package, cryptographic functionality, maintainers, and release services. Wyze's ordinary Terms require users not to be in U.S.-embargoed or “terrorist supporting” countries or on U.S. prohibited/restricted-party lists (§2.B), but that contractual statement is not a complete export analysis for this project.

### 2. Account safety and cloud behavior

- Require a user-created Wyze API key where the documented flow supports it. Do not automate account creation or ask users to disable 2FA.
- Keep the 2FA challenge user-driven. Do not retain one-time codes.
- Prefer refresh over repeated login. Model the documented two-day access-token and 30-day refresh-token expiries, while treating server responses as authoritative.
- Apply conservative client-side throttling even though Wyze does not publish a numeric quota: bounded concurrency, exponential backoff with jitter, `Retry-After` support, retry caps, and no retry for authentication/authorization failures.
- Make mutating or safety-sensitive actions explicit, typed, and opt-in. Avoid automatic retries for non-idempotent actions.
- Provide immediate credential revocation/logout and clear recovery steps for rate limits, 2FA changes, token theft, and account suspension.
- Use a dedicated test account and isolated owned devices for integration tests. Never run destructive or high-volume tests against production user accounts.

### 3. Credential handling

- Accept secrets at runtime through caller-provided callbacks or secret-store integrations. The SDK must not persist passwords, API keys, access tokens, refresh tokens, session cookies, or device secrets by default.
- Do not accept secrets in command-line arguments or URLs, where process listings, history, referrers, or logs may expose them.
- Redact by field name and value before structured logging. Cover authorization headers, cookies, email, API key/key ID, access/refresh tokens, 2FA codes, device MAC/serial IDs, IP addresses, media URLs, and request/response bodies. Redaction must occur before handing records to a logging sink.
- Errors and debug output must be safe to paste into a public issue without manual scrubbing. Test this invariant.
- Use TLS with normal certificate and hostname validation for cloud calls. Do not offer an “insecure” production switch.
- Never send credentials, device metadata, media, or usage telemetry to project maintainers. Any future telemetry must be separately designed, opt-in, minimized, documented, and covered by an appropriate privacy notice and retention/deletion process.

### 4. Privacy and physical-world safety

- Default to local processing and data minimization. Do not fetch camera media, thumbnails, biometrics, health data, contacts, call/SMS data, location, or event history unless the caller invokes a specific API that needs it.
- Return only requested fields where practical and avoid hidden caches. Document what each method transmits, retrieves, and retains.
- Treat device names, identifiers, presence/occupancy, network details, timestamps, and automation state as sensitive even if a statute does not label every field personal information.
- Do not include real household data in tests or examples. Use synthetic fixtures.
- Label APIs that can unlock doors, open garages, disable alarms/cameras, change access, or expose live/recorded media as safety-sensitive. Require explicit calls, avoid background activation, and document authorization and physical consequences.

### 5. Identity, disclosure, and documentation

- Use a package name and visual identity that do not suggest Wyze sponsorship. Do not use Wyze logos, app artwork, product trade dress, or “official” language.
- Put a prominent statement in the README, package description, generated docs, and registry page: “Unofficial community project; not affiliated with, endorsed by, or supported by Wyze Labs, Inc. Wyze is a trademark of its owner.”
- Describe cloud APIs and LAN protocols as unofficial and unstable. Do not promise compatibility, safety, continued access, or that use complies with every user's terms or local law.
- Publish a responsible-use section containing the authorization and prohibited-use boundaries above.
- Keep factual compatibility claims reproducible by model and firmware/app/service version; distinguish observed behavior from a supported Wyze contract.

### 6. Vulnerability disclosure

- Add a project `SECURITY.md`, a private reporting channel, supported-version policy, expected acknowledgement cadence, and coordinated-disclosure process before the first public release. GitHub documents [private vulnerability reporting](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/configure-vulnerability-reporting/configure-for-a-repository) for public repositories.
- For a suspected Wyze product/service vulnerability, stop broad testing, preserve minimal evidence securely, and report privately through Wyze's [vulnerability process](https://global.wyze.com/pages/security-report), last updated **January 2026**, at `security@wyze.com`. Wyze asks reporters not to disclose before a reasonable investigation period and states goals of acknowledgement within 48 business hours, updates at least every seven days, and resolution/mitigation in roughly three to four weeks depending on complexity.
- Do not publish live credentials, customer data, weaponized proofs, or details that enable account/device compromise. Coordinate separate fixes and advisories when a flaw affects both Wyze and this SDK.
- A project safe harbor can authorize good-faith testing of project-owned assets; it cannot authorize testing Wyze or third-party systems. CISA's [VDP template](https://www.cisa.gov/vulnerability-disclosure-policy-template) is a useful model, but legal review is appropriate before adopting safe-harbor language.

### 7. Licensing and contributions

- Add a standard OSI-approved license before calling the project open source or publishing to npm. Apache-2.0 is the recommended default candidate for its explicit patent grant, subject to owner approval.
- Add the matching SPDX identifier to `package.json`; preserve third-party notices; and state explicitly that the project license grants no Wyze trademark, service-access, device-data, or proprietary-code rights.
- Require contributors to certify authorship and licensing provenance, for example with a Developer Certificate of Origin sign-off process. Reject copied/decompiled code, leaked keys, proprietary schemas, firmware, app assets, and contributions of unclear origin.
- Inventory licenses and notices from the exact lockfile and packed artifact on every release. Review copyleft, source-offer, attribution, patent, and bundled-binary obligations separately.

### 8. Registry and supply-chain controls

- Publish from a dedicated scope/account if practical; require phishing-resistant 2FA for maintainers; keep at least two trusted release-capable maintainers; and document recovery/ownership transfer.
- Use an allowlist in `package.json#files`, then inspect the exact tarball with the registry's pack dry-run equivalent. npm's [`npm publish` documentation](https://docs.npmjs.com/cli/v11/commands/npm-publish/) recommends `npm pack --dry-run`; with this Bun project, the release check should still validate npm-compatible tarball contents before publication.
- Block release when secret scanning finds credentials or when the package includes research captures, `.env` files, local databases, logs, source maps containing secrets, or unnecessary internal docs.
- For an ordinary package, use npm [trusted publishing](https://docs.npmjs.com/trusted-publishers/) (page last edited **2026-06-04**) with OIDC, automatic provenance, a protected release environment, least workflow permissions, token-based publishing disabled, and immutable full-SHA-pinned actions. For declared dual-use content, use npm staged publishing and 2FA promotion as its newer policy requires.
- Release only from reviewed tags/commits after tests, type checks, lint, license review, secret scan, dependency review, tarball inspection, and provenance verification.
- Use semantic versioning, immutable release notes, and explicit deprecation/security advisories. Never silently republish a version.

### 9. Maintenance and exit

- Mark cloud and LAN surfaces experimental until supported by repeatable compatibility tests. Isolate protocols behind adapters so a policy or breakage event can disable one surface without destabilizing the rest.
- Re-check Wyze terms, privacy statement, API-key documentation, security-disclosure process, npm policies, and relevant §1201 rules before every minor/major release and at least quarterly. Record the checked effective/updated dates.
- Maintain a model/firmware/app/cloud compatibility matrix, but avoid probes that create unsafe traffic. Treat undocumented cloud behavior as changeable without notice.
- Define support windows, a security patch target, maintainer succession, credential recovery, and an end-of-life procedure before publication.
- If safe maintenance is no longer possible, deprecate the package with a clear registry notice, revoke publishing credentials, archive responsibly, and leave security guidance available. Do not transfer the package name to an unverified party.

## Pre-publication decision gate

Do not publish until all answers are “yes”:

- [ ] Written Wyze permission covers the cloud scope, **or** counsel and maintainers have explicitly accepted the residual cloud-contract risk.
- [ ] Research provenance supports lawful, minimal interoperability work; no access-control bypass or Wyze proprietary material is included.
- [ ] A standard project license, contributor provenance process, third-party notices, and exact-artifact license audit are complete.
- [ ] Package naming, branding, and disclosures cannot reasonably suggest Wyze sponsorship.
- [ ] Credentials are caller-controlled, nonpersistent by default, redacted before logging, and covered by tests.
- [ ] Rate limiting, refresh behavior, bounded retries, account recovery, and safety-sensitive action semantics are documented and tested.
- [ ] No default telemetry or unnecessary personal/media collection exists; fixtures are synthetic.
- [ ] `SECURITY.md`, private reporting, coordinated Wyze disclosure, supported versions, and incident response are ready.
- [ ] npm dual-use classification has been decided; required metadata, disclosure, staged publishing, and 2FA are configured if applicable.
- [ ] The packed artifact has passed tests, secret/license/dependency review, file allowlist inspection, and provenance-enabled release controls.
- [ ] At least two maintainers can securely release or recover the package, and deprecation/EOL procedures exist.

## Source currency and limitations

Primary sources were accessed on **2026-08-11**. Dates above are the effective, decision, final-rule, last-updated, or last-edited dates displayed by those sources where available. Wyze and npm may change policies after this research date. Statutory excerpts do not capture case law, national implementations, exceptions, defenses, remedies, or every jurisdiction. The technical recommendations reduce foreseeable risk but do not establish legal compliance.
