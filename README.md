# INFO 310 A Wi 26 - Manual Correction -> Quiz Changes Brief

## Quiz 1: Intro to Cybersecurity

### Question: "[__________] - Requires following a sequence of steps including detailed specifications of the desired (or undesirable) behavior; an analysis of the design of the hardware, software, and other components to show that the system will not violate the specifications..."
- **Type:** Short answer
- **Current accepted answers:** verification, accreditation, Verification or Accreditation, Verification/Accreditation
- **Issue:** worded it differently (e.g., "verification and accreditation", "accreditation/verification").
- **Recommendation:** Add to answer bank: `accreditation/verification`, `verification and accreditation`, `accreditation and verification`, `Verification & Accreditation`.

---

## Quiz 2: OSI, Networking and the Internet

### Question: "What is the binary long hand notation for a /8 subnet mask?"
- **Type:** Short answer
- **Current accepted answers:** `11111111 00000000 00000000 00000000`
- **Issue:** Students likely typed the same binary string with different spacing, dots, or formatting (e.g., `11111111.00000000.00000000.00000000`, `11111111000000000000000000000000`, or with inconsistent spaces).
- **Recommendation:**
  - Add to answer bank: `11111111.00000000.00000000.00000000` (dot-separated), `11111111000000000000000000000000` (no separators), and common spacing variants.
  - Alternative: Provide the expected format in the question text (e.g., "Use spaces between octets: XXXXXXXX XXXXXXXX XXXXXXXX XXXXXXXX").

---

## Quiz 3: Cryptography Review

### Question: "What type of encryption function is used to generate a digital fingerprint for data?"
- **Type:** Short answer
- **Current accepted answers:** hash, hash function, hash functions, hashing, hashing function, hashing functions, checksum, one way encryption
- **Issue:** Cryptographic hash not accepted.
- **Recommendation:** Add `one-way hash`, `message digest`, `digest`, `cryptographic hash`, `cryptographic hash function`. The answer bank is already comprehensive - this was likely an edge case.

---

## Quiz 4: App Layer, Architecture, Logging & 3rd Parties

### Question: "A [blank] is an external person or company that provides a service or technology as part of a contract."
- **Type:** Short answer
- **Current accepted answers:** 3rd party service, third party service
- **Issue:** A bunch of variants typed in from students, lot of correcting by me.
- **Recommendation:**
  - Add to answer bank: `third party`, `3rd party`, `vendor`, `third-party service`, `third party provider`, `3rd party vendor`, `contractor`, `service provider`, `third-party`, `3rd-party service`.

### Question: "[_____] data is a combination of structured and unstructured data and requires mapping or advanced tools to derive information."
- **Type:** Short answer
- **Current accepted answers:** big
- **Issue:** Only "big" is accepted. 
- **Recommendation:** Add `big data`, `Big Data`, `Big`, `BIG`. The single-word answer "big" without "data" is unusual — most students would naturally type the full term.

### Question: "A [blank] is a reusable software component developed to be either freely distributed or sold by an entity other than the original vendor of the development platform."
- **Type:** Short answer
- **Current accepted answers:** 3rd party component, third party component
- **Issue:** students used alternative phrasings.
- **Recommendation:** Add `third-party component`, `3rd-party component`, `third party library`, `3rd party library`, `third party plugin`, `library`, `third party software`.

### Question: "[________] is information that is protected against unwarranted disclosure. Access to this data should be safeguarded."
- **Type:** Short answer
- **Current accepted answers:** sensitive data
- **Issue:** minimal radius, students put sensitive, or sensitive information.
- **Recommendation:** Add `sensitive information`, `confidential data`, `confidential`, `sensitive`, `classified data`, `protected data`.

---

## Quiz 6: OWASP and Injection

### Question: "The name of the dictionary used to serve as a common baseline standard for weakness identification, mitigation, and prevention efforts is:"
- **Type:** Short answer
- **Current accepted answers:** CWE, Common Weakness Enumeration
- **Issue:** Partial or variant forms there is also a duplicate of this question & some students got them both - remove one.
- **Recommendation:** Add `common weakness enumeration`, `C.W.E.`, `CWE dictionary`, `CWE list`, `Common Weakness Enumeration (CWE)`.

### Question: "The name of the 501(c)(3) organization that has a mission to make software security visible, so that individuals and organizations are able to make informed decisions is:"
- **Type:** Short answer
- **Current accepted answers:** OWASP, Open Web Application Security Project - also a duplicate here I believe, double check.
- **Recommendation:** Add `open web application security project`, `O.W.A.S.P.`, `The OWASP Foundation`, `OWASP Foundation`, `Open Web Application Security Project (OWASP)` `Open Worldwide Application Security Project` (OWASP rebranded in 2023).

### Question: "A02:2021 - The second item listed in the OWASP top 10 is known as _________ Failures:"
- **Type:** Short answer
- **Current accepted answers:** Cryptographic, Cryptography
- **Issue:** they put cryptographic failures
- **Recommendation:** Add `crypto`, `Crypto`, `cryptographic failures`, `Cryptographic Failures`.

---

## Quiz 7: Hardening and Bug Bounty

### Question: "CVE stands for Common Vulnerabilities and Exposures and serves as a database of standard identifiers for a vulnerability or exposure."
- **Type:** True/False
- **Correct answer:** False
- **Issue:** CVE does stand for Common Vulnerabilities and Exposures, but it serves as a *dictionary/list*, not a *database*. The distinction is subtle and clearly confusing for students. A LOT of people got this wrong.
- **Recommendation:**
  - **Rewrite the question.** The current wording is misleading - CVE does stand for Common Vulnerabilities and Exposures, and the word "database" vs "dictionary" is a fine distinction that trips up most students.
  - Suggested alternatives:
    - "CVE stands for Common Vulnerabilities and Exposures and serves as a **dictionary** of standard identifiers." (True)
    - Make this a short-answer: "CVE serves as a _______ of standard identifiers" (answer: dictionary/list)
  - If keeping as true/false, add a clear explanation in the question stem about what makes the statement false for students reference.

### Question: "[_________] are used to control traffic into and out of your network based on a given criteria by checking packet source address, destination address, protocol and port number."
- **Type:** Short answer
- **Current accepted answers:** ACL, NACL, access control list, network access control list, extended access control lists, nacls, acls
- **Issue:** Despite an extensive answer bank decent bit of corrections
- **Recommendation:** Add `access lists`, `access control lists`

### Question: "Compensating Network Controls and Procedural or Physical Controls are examples of [_________]"
- **Type:** Short answer
- **Current accepted answers:** mitigation, mitigations, mitigating controls
- **Recommendation:** Add `mitigation strategies`, `security controls`, `mitigation controls`.

### Question: "[________] is the practice of explicitly allowing some identified entities access to a particular privilege, service, mobility, access or recognition, otherwise known as permitting known good."
- **Type:** Short answer
- **Current accepted answers:** whitelisting, white listing, allow listing, allowlisting
- **Recommendation:** Add `allowlist`, `whitelist`, `allow-listing`, `white-listing`, `Allow listing / White Listing`.

---

## Quiz 8: Remediation and Testing

### Question: "A [blank1] use case represents the ideal and successful interaction between a user and a system to accomplish a certain task, whereas a [blank2] represents the interaction between a user and a system..."
- **Type:** Fill in multiple blanks
- **Current accepted answers:** positive (blank1), negative (blank2)
- **Issue:** Especially how the last blank is worded it pushes students to add the extra "use case" at the end.
- **Recommendation:**
  - Add for blank1: `positive use case`
  - Add for blank2: `negative use case'

### Question: "[blank] testing is performed by both testers and developers and includes both positive and negative test cases."
- **Type:** Short answer
- **Current accepted answers:** System, Integration
- **Issue:** some responses were fully typed out "system testing", "integration testing"
- **Recommendation:** Add `system testing`, `integration testing`

### Question: "[blank] tests are the final step of deployment prior to the maintenance mod phase of the SDLC."
- **Type:** Short answer
- **Current accepted answers:** Acceptance, acceptance
- **Issue:** typed out more full responses such as user acceptance.
- **Recommendation:** Add `acceptance testing`, `user acceptance testing`, `UAT`, `user acceptance`.

### Question: "[blank] is a framework that integrates security into all phases of the software development lifecycle."
- **Type:** Short answer
- **Current accepted answers:** DevSecOps
- **Issue:** Only one accepted answer, some students added spaces.
- **Recommendation:** Add `dev sec ops`

### Question: "[blank] testing is a software testing process that aims to verify that the existing features and functionalities of the software still work as expected after any code changes, bug fixes, or system enhancements."
- **Type:** Short answer
- **Current accepted answers:** regression
- **Recommendation:** Add  `regression testing`

### Question: "refers to the practice of automatically and frequently integrating code changes into a shared source code repository."
- **Type:** Short answer
- **Current accepted answers:** Continuous integration, CI
- **Recommendation:** Add `C.I.`, `CI/CD`. 


---
