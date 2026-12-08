# Post-Quantum Cryptography and Keycloak

Date: 2026-12-08

## Executive summary

- NIST published FIPS 203 (ML-KEM key establishment), 204 (ML-DSA signatures) and 205 (SLH-DSA signatures) on 2024-08-13. Falcon and HQC remain in standardization.
- EU roadmap: Member States should begin by end-2026 and transition critical-infrastructure protection as soon as possible, by end-2030. US federal high-value assets and high-impact systems outside National Security Systems: PQC key establishment by 2030-12-31 and digital signatures by 2031-12-31. OMB targets the remaining systems by 2035, based on risk and commercial availability.
- Oracle JDK 25.0.5 already includes hybrid ML-KEM key exchange for TLS 1.3. Keycloak 26.8.2 supports OpenJDK 17, 21 and 25 (all LTS), recommends 25 for production, and ships its container on 21. JDK 27 is outside the published support matrix. A future non-LTS baseline is unconfirmed.
- Keycloak 26.7.0 shipped stronger symmetric-key and cookie-hash defaults. The development branch now has ML-DSA key generation, keystore loading and WebAuthn changes. OAuth/OIDC ML-DSA signing and hybrid TLS are still tracked separately. The 27.0 release milestone is due 2027-03-31. Full PQC delivery by that date is unconfirmed.
- Keycloak’s guide documents FIPS 140-2 mode. Keycloak 26.8.2 and main pin bc-fips 2.1.3. CMVP certificate #4943 covers BC-FJA 2.1.1 under FIPS 140-3. Version 2.1.3 has a separate algorithm-validation record, A9227. Neither record establishes validated PQC operation in Keycloak.
- Keycloak 27's FIPS qualification ticket is open. It tracks the choice of Java 21 or 25 with `bc-fips` 2.1.3 on RHEL and UBI. BC separately published a 2.1.4 candidate with PQC work and reported that algorithm testing had started. [Keycloak qualification decision](https://github.com/keycloak/keycloak/issues/55536) · [BC candidate](https://github.com/bcgit/bc-java/issues/2434#issuecomment-5963523203) · [BC testing update](https://github.com/bcgit/bc-java/issues/2434#issuecomment-6737881979)

- Sebastian Łaskawiec prototyped two ways to connect Keycloak to an OpenSSL FIPS provider. The GlaSSLess PR closed without merging. The Project Brisbane/JipherJCE PR remains an open draft. [Keycloak discussion #51896](https://github.com/keycloak/keycloak/discussions/51896) · [GlaSSLess PR](https://github.com/keycloak/keycloak/pull/51082) · [Brisbane PR](https://github.com/keycloak/keycloak/pull/53711)


## Glossary

- PQC: post-quantum cryptography; cryptography intended to resist attacks from cryptographically relevant quantum computers.
- CRQC: cryptographically relevant quantum computer; a quantum computer capable of breaking currently deployed public-key cryptography at useful scale.
- ML-KEM: Module-Lattice-Based Key-Encapsulation Mechanism; NIST FIPS 203 key-establishment algorithm, derived from Kyber.
- ML-DSA: Module-Lattice-Based Digital Signature Algorithm; NIST FIPS 204 signature algorithm, derived from Dilithium.
- SLH-DSA: Stateless Hash-Based Digital Signature Algorithm; NIST FIPS 205 signature algorithm, derived from SPHINCS+.
- FN-DSA: Falcon-derived digital signature algorithm planned by NIST, but not finalized as a FIPS standard as of this report.
- HQC: Hamming Quasi-Cyclic key-encapsulation algorithm selected by NIST for future standardization, but not finalized as a FIPS standard as of this report.
- KEM: key encapsulation mechanism; public-key primitive used to establish shared secrets.
- Hybrid TLS: TLS key exchange combining classical and PQC algorithms so security does not rely only on one new primitive.
- CNSA 2.0: NSA Commercial National Security Algorithm Suite 2.0 for National Security Systems.
- NSS: U.S. National Security Systems.
- JSSE: Java Secure Socket Extension, the standard Java TLS/SSL stack.
- JEP: JDK Enhancement Proposal, the OpenJDK mechanism used to define major JDK features.


## Timeline diagram

```mermaid
gantt
    title PQC, JDK, and Keycloak timeline
    dateFormat  YYYY-MM-DD
    axisFormat  %Y-%m

    section Standards and Policy
    NIST FIPS 203/204/205 approved        :milestone, nist1, 2024-08-13, 0d
    EU recommended transition start by     :milestone, eu1, 2026-12-31, 0d
    U.S. TLS 1.3/successor support date   :milestone, us1, 2030-01-02, 0d
    EU recommended critical infrastructure target        :milestone, eu2, 2030-12-31, 0d
    US federal HVA/high impact PQ key establishment :milestone, fed1, 2030-12-31, 0d
    US federal HVA/high impact PQ signatures :milestone, fed2, 2031-12-31, 0d

    section JDK
    JDK 24 ML-KEM/ML-DSA APIs             :milestone, jdk24, 2025-03-18, 0d
    JDK 25 LTS with PQC APIs              :milestone, jdk25, 2025-09-16, 0d
    JDK 27 hybrid TLS 1.3 released         :milestone, jdk27, 2026-09-15, 0d

    Oracle JDK 25.0.5 hybrid TLS          :milestone, jdk25u, 2026-10-20, 0d

    section Keycloak
    PQC umbrella opened                   :milestone, kc0, 2025-10-24, 0d
    Keycloak 26.7.0 release      :milestone, kc267, 2026-07-09, 0d
    Keycloak 27 PQC readiness milestone   :milestone, kc27, 2027-03-31, 0d
```

## Key dates

| Date | Driver | What changes | Keycloak impact |
| --- | --- | --- | --- |
| 2024-08-13 | NIST | FIPS 203, 204 and 205 published. | Standards for ML-KEM key establishment and ML-DSA and SLH-DSA signatures. |
| 2026-07-09 | Keycloak 26.7.0 | Release published. | New AES key providers default to 256 bits. Two session cookies use SHA-384. |
| 2026-09-15 | JDK 27 | Hybrid key exchange in TLS 1.3 released. | Available to applications using JSSE on this JDK. |
| 2026-10-20 | Oracle JDK 25.0.5 | Hybrid TLS backport released. | Available on the JDK 25 LTS line. |
| End of 2026 | EU roadmap | Recommended start of Member State transitions. | Planning target for affected operators. |
| 2027-01-29 | Keycloak development milestone | PQC readiness investigation due. | Planning checkpoint. |
| 2027-03-31 | Keycloak release milestone | PQC readiness umbrella assigned to 27.0. | Release planning target. |
| 2030-01-02 | US federal TLS | Agencies must support TLS 1.3 or a successor. | Applies to covered deployments. |
| End of 2030 | EU roadmap | Recommended transition of critical-infrastructure protection. | Applies to covered infrastructure. |
| 2030-12-31 / 2031-12-31 | US federal PQC | Covered non-NSS high-value assets and high-impact systems must transition key establishment, then signatures. | Separate deadlines for the two cryptographic functions. |
| 2035 | OMB | Final phase targets remaining systems based on risk and commercial availability. | Migration planning for remaining covered systems. |

## Government timelines

### European Union

- The June 2025 roadmap recommends that Member States begin the transition by the end of 2026. It recommends transitioning protection of critical infrastructure as soon as possible and by the end of 2030. [European Commission](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)

### Poland

- Poland published its national migration plan as a recommendation of the Government Plenipotentiary for Cybersecurity. [Ministry of Digital Affairs](https://www.gov.pl/web/cyfryzacja/krajowy-plan-migracji-do-kryptografii-postkwantowej)
- For essential and important entities, section III.2–5 recommends cryptographic asset analysis, dependency mapping, risk analysis and supply-chain measures from 2027-12-31. For newly acquired ICT used in covered service processes, it recommends listed quantum-resistant mechanisms from 2028-03-31. It recommends gradual parallel deployment through 2030-06-30 and quantum-resistant mechanisms, including hybrids, thereafter. [National plan](https://www.gov.pl/attachment/7c94266f-3572-4a82-953c-e8bbe3790ed1)

### United States - civilian federal systems

- Executive Order 14412, section 4(b), directs OMB to require agencies to transition high-value assets and high-impact systems outside NSS to PQC for key establishment by 2030-12-31 and digital signatures by 2031-12-31. [Executive order](https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/)
- OMB M-26-15 prioritizes those systems, systems with highly sensitive data and systems agencies identify as particularly vulnerable. Its objective is to mitigate as much quantum risk as feasible by 2030-12-31. Its final phase targets remaining systems by 2035, considering risk and available commercial offerings. Agencies must support TLS 1.3 or a successor by 2030-01-02. TLS version support and PQC key establishment have separate requirements. [OMB M-26-15](https://www.whitehouse.gov/wp-content/uploads/2026/06/m-26-15-execution-of-the-migration-to-post-quantum-cryptography.pdf)
- NIST published the final IR 8547 on 2026-10-27. Its schedule deprecates quantum-vulnerable public-key cryptography after 2030 and disallows its use under NIST standards and guidelines after 2035. [NIST publications](https://csrc.nist.gov/Projects/Post-Quantum-Cryptography/publications) · [Final report](https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf)

### U.S. DoD / NSS / NSA

- NSA expects new NSS deployments to comply with CNSA 2.0 from 2027-01-01, subject to exceptions in the applicable profiles. NSA describes a separate transition for fielded equipment and expects equipment transitions by 2030-12-31. [NSA CNSA 2.0 FAQ](https://media.defense.gov/2022/Sep/07/2003071836/-1/1/1/CSI_CNSA_2.0_FAQ_.PDF)
- On 2026-12-02 NSA advised immediate acceleration, including inventorying cryptographic dependencies, prioritizing firmware signatures and hardware roots of trust, specifying CNSA 2.0 in acquisitions and planning replacements for fielded equipment. [NSA advisory announcement](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)

- The departmental CIO memo requires component migration leads, submission of PQC engagement artifacts and verification of identified mitigations before acquisition or engagement. It restricts QKD for security purposes unless an exception is granted. [CIO memorandum and attachment](https://dodcio.defense.gov/Portals/0/Documents/Library/PreparingForMigrationPQC.pdf)

## FIPS mode and FIPS 140

- FIPS 203, 204 and 205 specify algorithms. NIST lists Falcon and HQC as selected for future standards. [NIST PQC standardization](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization)
- CAVP validates algorithm implementations. ACVP is the test protocol. CMVP validates cryptographic modules. Algorithm validation alone does not establish module validation. Since 2026-09-22 only FIPS 140-3 validations remain on CMVP's active list. [CAVP](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program) · [ACVP](https://pages.nist.gov/ACVP/) · [CMVP FAQ, CL-4](https://csrc.nist.gov/projects/cryptographic-module-validation-program/faqs)
- Keycloak's FIPS guide documents FIPS 140-2 mode, requires separately supplied Bouncy Castle FIPS JARs, reports integration testing on OpenJDK 25 and recommends OpenJDK 21 for this configuration. [Release guide source](https://github.com/keycloak/keycloak/blob/26.8.2/docs/guides/server/fips.adoc)
- Upstream PR #53182 updated the following dependency pins. The new values are present in release 26.8.2 and in the inspected main commit. [Upgrade diff](https://github.com/keycloak/keycloak/commit/1bf99e3722ec78b9e285673c2ad6962d407a09bf) · [26.8.2 POM](https://github.com/keycloak/keycloak/blob/26.8.2/pom.xml#L77-L80) · [Main POM](https://github.com/keycloak/keycloak/blob/34d4e7c579700adcc99c3f9f45e3c514e6159340/pom.xml#L82-L85)

| Artifact | Before | After |
| --- | --- | --- |
| bc-fips | 2.1.2 | 2.1.3 |
| bctls-fips | 2.1.22 | 2.1.25 |
| bcpkix-fips | 2.1.10 | 2.1.13 |
| bcutil-fips | 2.1.5 | 2.1.8 |

- CMVP #4943 is an active, interim FIPS 140-3 Level 1 validation for BC-FJA 2.1.1 in approved mode. NIST records a certificate update on 2026-11-10. Its tested configurations list Java 8, 11, 17 and 21. The vendor describes 2.1.3 as a patched release going into submission. [CMVP #4943](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4943) · [Vendor release record](https://www.bouncycastle.org/download/bouncy-castle-java-fips/)
- CAVP A9227 lists BC-FJA 2.1.3, first validated 2026-11-05, including Java 25 test configurations. That record establishes algorithm testing on the listed environments. The vendor lists ML-KEM, ML-DSA and SLH-DSA as additions in the 2.2.0 FIPS stream, described as early access and under test. These records do not establish validated PQC operation for Keycloak's 2.1.3 configuration. [CAVP A9227](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=22096) · [BC Java FIPS roadmap](https://www.bouncycastle.org/download/bouncy-castle-java-fips/roadmap/)
- Open issue #49820 proposes retiring the FIPS 140-2 deployment target for Keycloak 27, qualifying a specific provider/JDK/host combination for 140-3 and documenting migration from 26.x. It has no assigned milestone. Its acceptance criteria include testing the distribution and container on a FIPS-enabled host. Strict and non-strict modes select provider behavior. [Transition proposal](https://github.com/keycloak/keycloak/issues/49820)
- Operators asked whether a FIPS-enabled SLES container or an existing RHEL 9 deployment with BCFKS and an approved-mode startup message establishes 140-3 support. The discussion records the questions. The transition issue tracks the configuration evidence and migration guidance. [Operator discussion #48712](https://github.com/keycloak/keycloak/discussions/48712) · [Transition proposal](https://github.com/keycloak/keycloak/issues/49820)
- The Keycloak Dev mailing list announced EdDSA support in FIPS 140-2 mode in 26.4.0. EdDSA and ML-DSA are distinct signature schemes. [Keycloak Dev announcement](https://groups.google.com/g/keycloak-dev/c/Tq97C7i5yB0) · [ML-DSA standard](https://doi.org/10.6028/NIST.FIPS.204)
- OpenSSL 3.5 added ML-KEM, ML-DSA and SLH-DSA to the library. The Brisbane PoC pairs its OpenSSL 3.5.9 runtime with the separate 3.1.2 FIPS provider. CMVP #4985 covers that provider in approved mode. Its approved-algorithm list contains none of those three PQC algorithms. [OpenSSL 3.5 release notes](https://www.openssl-library.org/news/openssl-3.5-notes/) · [PoC report](https://github.com/slaskawi/keycloak/blob/675881cd85e0beeee8bf85da42df0953328da7b6/docs/brisbane-poc.md) · [CMVP #4985](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4985) · [Module security policy, table 2](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp4985.pdf)


**Which JVM and module can Keycloak qualify?**

| Combination | Published evidence | Consequence for Keycloak |
| --- | --- | --- |
| BC-FJA 2.1.1 + Java 21 | CMVP #4943 names 2.1.1. Java 21 on Ubuntu 22.04 appears in the tested configurations. The security policy lists Java 21 on Red Hat Enterprise Linux among the vendor-affirmed environments in table 3. [Certificate](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4943) · [Security policy](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp4943.pdf) | Using 2.1.1 would reverse the provider upgrade and lose subsequent fixes, including the Java 17/21 native-resource disposal fix in 2.1.2. The qualification ticket requires an explicit security decision for that downgrade. [Qualification criteria](https://github.com/keycloak/keycloak/issues/55536) |
| BC-FJA 2.1.3 + Java 21 | This is the provider version and JDK recommended by Keycloak's released FIPS guide. The module version on #4943 differs. [Guide](https://www.keycloak.org/server/fips) · [Certificate](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4943) | For 27, the open qualification ticket requests the exact JDK build, RHEL host, UBI image and applicable certificate and security-policy provisions. [Keycloak #55536](https://github.com/keycloak/keycloak/issues/55536) |
| BC-FJA 2.1.3 + Java 25 | Keycloak reports integration testing. NIST A9227 records algorithm tests on Ubuntu 22.04 with Java 25. [Keycloak FIPS guide](https://www.keycloak.org/server/fips) · [NIST algorithm record](https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=22096) | Module-validation coverage for the proposed RHEL/UBI deployment remains open. A BC maintainer expected the JAR to run on Java 25 and described the JVM change as requiring lab retesting, paperwork and NIST fees to extend validation. [Keycloak #55536](https://github.com/keycloak/keycloak/issues/55536) · [BC maintainer statement](https://github.com/bcgit/bc-java/issues/2271#issuecomment-4540951141) |

**BC updates and reported JVM behavior**

- **Java 17 and 21, native-resource disposal.** BC reports that 2.1.1 improved a garbage-collection problem but users still reported failures associated with its disposal daemon. Version 2.1.2 used reachability fencing on Java 9 and later to release native resources promptly (CVE-2025-12194). [BC release notes, 2.1.1 and 2.1.2](https://support.keyfactor.com/hc/en-us/articles/53287242078619-Bouncy-Castle-Java-FIPS-2-1-X-release-notes)
- **Java 9 and later, key-material cleanup.** BC 2.1.3 replaced finalizer-based cleanup for several key and engine types with `java.lang.ref.Cleaner`. The previous cleanup could contribute to an `OutOfMemoryError` on newer JVMs (CVE-2026-13505). Keycloak merged its 2.1.3 dependency update on 2026-09-25. [BC release notes, 2.1.3](https://support.keyfactor.com/hc/en-us/articles/53287242078619-Bouncy-Castle-Java-FIPS-2-1-X-release-notes) · [Keycloak upgrade](https://github.com/keycloak/keycloak/pull/53182)
- **CPU entropy in virtualized CI.** BC 2.1.3 bounded retries when native CPU entropy instructions fail. Keycloak subsequently recorded intermittent `RDSEED` failures in its FIPS CI jobs. The upstream BC issue concerns the x86-64 native entropy path across OpenJDK 17, 21 and 25. [BC release notes](https://support.keyfactor.com/hc/en-us/articles/53287242078619-Bouncy-Castle-Java-FIPS-2-1-X-release-notes) · [Keycloak CI evidence](https://github.com/keycloak/keycloak/issues/53308) · [BC upstream issue](https://github.com/bcgit/bc-java/issues/2434)
- **BC-FJA 2.1.4 candidate.** On 2026-10-03 a BC maintainer reported that changing entropy handling required new tests, certificates and entropy-source validation declarations. BC also added ML-KEM, ML-DSA and SLH-DSA to the candidate work. On 2026-11-09 the maintainer reported that ACVP testing had started and on 2026-12-06 posted an updated candidate. Keycloak 26.8.2 pins 2.1.3. [BC scope and lab work](https://github.com/bcgit/bc-java/issues/2434#issuecomment-5963523203) · [Testing update](https://github.com/bcgit/bc-java/issues/2434#issuecomment-6737881979) · [December candidate](https://github.com/bcgit/bc-java/issues/2434#issuecomment-7451792970) · [Release POM](https://github.com/keycloak/keycloak/blob/26.8.2/pom.xml#L77-L80)

## JDK / OpenJDK PQC status

- JDK 21 introduced the KEM API. JDK 24 added ML-KEM and ML-DSA implementations. JDK 25 includes both. Oracle JDK 21.0.13 also includes the algorithm backports. [JEP 452](https://openjdk.org/jeps/452) · [JEP 496](https://openjdk.org/jeps/496) · [JEP 497](https://openjdk.org/jeps/497) · [Oracle 21.0.13](https://www.oracle.com/java/technologies/javase/21-0-13-relnotes.html)
- JDK 27 reached GA on 2026-09-15 with hybrid TLS 1.3 key exchange in JSSE. Oracle backported it to JDK 25.0.5 in October 2026. Oracle plans hybrid TLS for JDK 21 in H1 2027. [JDK 27](https://openjdk.org/projects/jdk/27/) · [JEP 527](https://openjdk.org/jeps/527) · [Oracle 25.0.5](https://www.oracle.com/java/technologies/javase/25-0-5-relnotes.html) · [Oracle LTS roadmap](https://blogs.oracle.com/java/post-quantum-cryptography-in-long-term-support-jdk-releases)
- RFC 9954 describes hybrid key exchange in TLS 1.3. RFC 10024 defines X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024. Negotiating one protects key establishment. The handshake's authentication signature is a separate choice. [RFC 9954](https://www.rfc-editor.org/rfc/rfc9954.html) · [RFC 10024](https://www.rfc-editor.org/rfc/rfc10024.html)
- Oracle plans JDK 29 LTS for September 2027. Keycloak 26.8.2 lists OpenJDK 17, 21 and 25 as supported, recommends 25 for production and builds its container with OpenJDK 21. The published matrix establishes current support. A future policy adopting or excluding non-LTS baselines is unconfirmed. [Oracle support roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) · [Keycloak supported configurations](https://www.keycloak.org/server/supported-configurations) · [26.8.2 Dockerfile](https://github.com/keycloak/keycloak/blob/26.8.2/quarkus/container/Dockerfile)
- On 2026-10-01, Denis Gauthier confirmed in the OpenSSL community discussion that Project Brisbane had reached GA and that there were no plans to bundle it by default in OpenJDK. This was the provider project's release status. The Keycloak integration has its own draft PR. [OpenSSL community exchange](https://openssl-communities.org/d/BEM3ulK9/source-code-for-project-brisbane-aka-jipher-is-now-available) · [Keycloak PR #53711](https://github.com/keycloak/keycloak/pull/53711)


## Keycloak PQC status

### Current project position

- The [PQC readiness umbrella](https://github.com/keycloak/keycloak/issues/43690) is open. The initial phase targets operator rollout and evaluation. PQC defaults and deprecation of legacy algorithms are later stages. [Readiness investigation](https://github.com/keycloak/keycloak/issues/45168)
- The readiness umbrella also tracks tests for PQC certificate loading, load testing, embedded Infinispan, reverse-proxy examples and authentication flows. All five issues were open on 2026-12-08. [Truststores](https://github.com/keycloak/keycloak/issues/50680) · [Load testing](https://github.com/keycloak/keycloak/issues/50938) · [Infinispan](https://github.com/keycloak/keycloak/issues/50868) · [Proxies](https://github.com/keycloak/keycloak/issues/50941) · [Authentication flows](https://github.com/keycloak/keycloak/issues/52814)


### Keycloak planning dates

- Latest upstream release checked: 26.8.2, published 2026-11-05. The readiness umbrella is open in the 27.0 Release milestone, due 2027-03-31. The readiness investigation is open in the 27.0 Development Milestone, due 2027-01-29. [Release 26.8.2](https://github.com/keycloak/keycloak/releases/tag/26.8.2) · [Milestones](https://github.com/keycloak/keycloak/milestones)

### Research and readiness work

| Upstream issue | Status on 2026-12-08 | GitHub milestone |
| --- | --- | --- |
| [Create inventory of cryptography in Keycloak (#48819)](https://github.com/keycloak/keycloak/issues/48819) | Open | 27.0 Development Milestone |
| [Cryptographic Inventory for Keycloak (#46336)](https://github.com/keycloak/keycloak/issues/46336) | Open | Unassigned |
| [FIPS 203/204/205 (#32528)](https://github.com/keycloak/keycloak/issues/32528) | Open | Unassigned |
| [Review if there are any areas not identified around PQC readiness (#48829)](https://github.com/keycloak/keycloak/issues/48829) | Open | 27.0 Development Milestone |
| [Create a plan for documentation around PQC readiness (#48830)](https://github.com/keycloak/keycloak/issues/48830) | Open | 27.0 Development Milestone |
| [Investigate and plan what is needed for OpenID Connect and OAuth 2.0 to be PQC ready (#48824)](https://github.com/keycloak/keycloak/issues/48824) | Open | 27.0 Development Milestone |
| [Add ML-DSA `SignatureProviderFactory` and `ClientSignatureVerifierProviderFactory‎` (#43684)](https://github.com/keycloak/keycloak/issues/43684) | Open | Unassigned |
| [Support FN-DSA for OAuth and OpenID Connect (#43693)](https://github.com/keycloak/keycloak/issues/43693) | Open | Unassigned |

### JDK references in Keycloak PQC tickets

- The hybrid TLS ticket names JEP 527 and the JDK 25 and 21 backport timelines. The outbound HTTP client ticket describes Vert.x/Netty as a route to native TLS engines. [Hybrid TLS](https://github.com/keycloak/keycloak/issues/43691) · [HTTP client](https://github.com/keycloak/keycloak/issues/49968)

| Upstream issue | Status on 2026-12-08 | GitHub milestone |
| --- | --- | --- |
| [Add support for OpenJDK 25 (#43265)](https://github.com/keycloak/keycloak/issues/43265) | Open | 27.0 Development Milestone |
| [Support Java 25 with FIPS enabled (#45906)](https://github.com/keycloak/keycloak/issues/45906) | Open | 27.0 Release |
| [Update container images to use OpenJDK 25 (#45830)](https://github.com/keycloak/keycloak/issues/45830) | Open | 27.0 Development Milestone |

### Protocol areas

- OAuth/OIDC: RFC 9964 specifies ML-DSA for JOSE and COSE, including the AKP key type. The Keycloak OAuth/OIDC milestone and the issue for issuing and verifying ML-DSA tokens are open. AKP parsing merged in 2025. ML-DSA key generation merged into main on 2026-11-16 and keystore loading on 2026-12-02. The latter change uses Bouncy Castle to generate keys. Both merges postdate release 26.8.2. [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964.html) · [OAuth/OIDC](https://github.com/keycloak/keycloak/issues/48821) · [Token support](https://github.com/keycloak/keycloak/issues/43692) · [AKP parsing](https://github.com/keycloak/keycloak/pull/44203) · [Generation](https://github.com/keycloak/keycloak/pull/55099) · [Keystores](https://github.com/keycloak/keycloak/pull/55395)
- SAML: the 26.7 investigation closed. Its scope was to identify the work needed for PQC readiness. [SAML investigation](https://github.com/keycloak/keycloak/issues/48825)
- WebAuthn: Keycloak merged WebAuthn4J 0.32.0 and ML-DSA policy work into main on 2026-11-26. The parent issue is closed. Its prerequisite checklist still leaves FIDO conformance vectors and production browser/authenticator support unchecked. [Merged PR](https://github.com/keycloak/keycloak/pull/54556) · [WebAuthn tracker](https://github.com/keycloak/keycloak/issues/50084)
- OAuth/OIDC has separate open tasks for issuing ML-DSA tokens, verifying tokens signed by clients, client assertions and brokered OIDC providers. Users specifically requested ML-DSA-65 for access and ID tokens in discussion #40496. [Issuance](https://github.com/keycloak/keycloak/issues/44143) · [Verification](https://github.com/keycloak/keycloak/issues/44144) · [Client assertions](https://github.com/keycloak/keycloak/issues/54951) · [OIDC identity providers](https://github.com/keycloak/keycloak/issues/54952) · [User request](https://github.com/keycloak/keycloak/discussions/40496#discussioncomment-17398736)
- Two open 27.0 release-milestone issues track HPKE for JWE and composite ML-DSA plus ECDSA or EdDSA signatures for JOSE/COSE. A separate FAPI policy issue conditions ML-DSA acceptance on inclusion in the FAPI 2.0 Security Profile. SAML implementation remains open following the closed investigation. [HPKE](https://github.com/keycloak/keycloak/issues/50299) · [Composite signatures](https://github.com/keycloak/keycloak/issues/50304) · [FAPI](https://github.com/keycloak/keycloak/issues/52819) · [SAML](https://github.com/keycloak/keycloak/issues/50292)


- **OpenJDK and BC ML-DSA keys.** Keycloak's merged keystore change records that OpenJDK can identify a key with the generic algorithm name `ML-DSA`, while the BC path needs its parameter set, such as `ML-DSA-44`. Keycloak now loads keys with BC when possible and converts them otherwise. This is a key-provider interoperability fix on main. [Implementation and rationale](https://github.com/keycloak/keycloak/pull/55395)

### TLS and outbound HTTP

- TLS: Keycloak tracks hybrid key exchange for incoming HTTPS and outgoing HTTPS, LDAP, JDBC and cache connections. Issue #43691 is open. It conditions supported status on coverage of all requests. PR #55822 is open. The TLS investigation and Vert.x HTTP client issues are closed. [Hybrid TLS](https://github.com/keycloak/keycloak/issues/43691) · [Implementation PR](https://github.com/keycloak/keycloak/pull/55822) · [TLS investigation](https://github.com/keycloak/keycloak/issues/48820) · [HTTP client](https://github.com/keycloak/keycloak/issues/49968)
- PR #55822 proposes configuring named groups at the JVM level. The author describes handshake tests and identifies end-to-end testing against a real PQC client and server as a gap. [PR design and test scope](https://github.com/keycloak/keycloak/pull/55822)


- **JDK 25.0.5 hybrid TLS in FIPS CI.** Maven failed to download a dependency because TLS key-pair generation for `X25519MLKEM768` failed in the FIPS test environment. On 2026-10-28 Keycloak merged a change that excludes that group from the Maven JVM's named groups in the FIPS unit and integration test scripts. The change applies to the build process. [Failure](https://github.com/keycloak/keycloak/issues/54398) · [Merged script changes](https://github.com/keycloak/keycloak/pull/54399/files)

### Defaults and modes

- Keycloak published 26.7.0 on 2026-07-09. It raised the default for newly generated AES key providers from 128 to 256 bits and switched KC_AUTH_SESSION_HASH and KEYCLOAK_SESSION from SHA-256 to SHA-384. Existing realm AES keys retain their configured sizes. These are symmetric cryptography changes. [Release](https://github.com/keycloak/keycloak/releases/tag/26.7.0) · [Tagged migration notes](https://github.com/keycloak/keycloak/blob/26.7.0/docs/documentation/upgrading/topics/changes/changes-26_7_0.adoc)
- The PQC modes proposal remains open in the 27.0 Development Milestone. The cookie investigation and the cookie readiness milestone are closed. [Modes](https://github.com/keycloak/keycloak/issues/49851) · [Investigation](https://github.com/keycloak/keycloak/issues/48827) · [Cookie milestone](https://github.com/keycloak/keycloak/issues/49865)

### Older / rejected discussion

- The 2024 password-hashing proposal closed as not planned. The subsequent investigation into existing password hashing also closed. [Original discussion](https://github.com/keycloak/keycloak/discussions/32007) · [Proposal](https://github.com/keycloak/keycloak/issues/32008) · [Investigation](https://github.com/keycloak/keycloak/issues/48828)

### Pull requests

- The two previously reported open ML-DSA PRs closed without merging. PR #50358 for OIDC signing remains open. [#44238](https://github.com/keycloak/keycloak/pull/44238) · [#44597](https://github.com/keycloak/keycloak/pull/44597) · [#50358](https://github.com/keycloak/keycloak/pull/50358)
- Merged into main after 26.8.2: [ML-DSA key generation](https://github.com/keycloak/keycloak/pull/55099), [WebAuthn ML-DSA changes](https://github.com/keycloak/keycloak/pull/54556) and [ML-DSA keystore loading](https://github.com/keycloak/keycloak/pull/55395). The [hybrid key exchange PR](https://github.com/keycloak/keycloak/pull/55822) is open.

Sebastian Łaskawiec opened both OpenSSL-backed FIPS integration PRs. In discussion #51896 he requested feedback on GlaSSLess on 2026-08-20 and posted the Brisbane comparison on 2026-10-12. Both prototypes use a Keycloak factory to create an adapter that registers a Java security provider. [Design discussion and comparison](https://github.com/keycloak/keycloak/discussions/51896)

| Prototype | Keycloak integration and recorded evidence | Upstream status on 2026-12-08 |
| --- | --- | --- |
| GlaSSLess | Auto-selection prefers installed BCFIPS and otherwise selects GlaSSLess. The PoC also allows explicit provider selection. Its report records GlaSSLess 0.13.0, an OpenSSL 3.5.5 runtime, the RHEL 9 OpenSSL FIPS provider based on 3.0.7 and successful strict-mode startup. [Pinned PoC report](https://github.com/slaskawi/keycloak/blob/d27e907ef93adba6e8e573a52454aa4243a21165/glassless_report.md) | Opened 2026-07-22. Closed unmerged on 2026-09-23. [PR #51082](https://github.com/keycloak/keycloak/pull/51082) |
| Project Brisbane / JipherJCE | BCFIPS remains the FIPS default. The prototype enables Brisbane at build time on JDK 25 and configures JipherJCE enforcement before initialization. Strict mode checks provider priority. The author reports loading OpenSSL 3.5.9 and FIPS provider 3.1.2 on macOS and Linux ARM64. JipherJCE supplies neither the Java KeyStore SPI nor JSSE. TLS, certificate-path validation and keystore operations require a separate provider audit. [Pinned PoC report](https://github.com/slaskawi/keycloak/blob/675881cd85e0beeee8bf85da42df0953328da7b6/docs/brisbane-poc.md) | Opened 2026-10-07. Open draft, unmerged. [PR #53711](https://github.com/keycloak/keycloak/pull/53711) |
