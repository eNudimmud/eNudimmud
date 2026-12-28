# Engineering case studies

[Back to profile](../README.md)

## Mobile-first remote 3D — Blender Cloud Agent

**Problem:** operate a 3D workspace from a phone without local Blender or GPU.

**Approach:** persistent SQLite projects, bounded scene proposals, explicit confirmation, asynchronous render jobs and isolated Blender workers. Portable project export/import supports recovery.

**Evidence:** [source](https://github.com/eNudimmud/Blender-Cloud-Agent), [validation record](https://github.com/eNudimmud/Blender-Cloud-Agent/blob/main/docs/VALIDATION.md), [successful CI, 20 October 2026](https://github.com/eNudimmud/Blender-Cloud-Agent/actions/runs/39472802728). The run includes real Blender execution, container isolation, durable restart and HTTPS browser tests.

**Boundary:** single-owner MVP; Android browser emulation is not physical-device certification.

## Governed agent execution — E*NKI Engine

**Problem:** distinguish agent proposals from authorized execution and record decisions.

**Approach:** TypeScript runtime, policy checks, human approval, skill contracts and audit records.

**Evidence:** [source](https://github.com/eNudimmud/E-NKI-Engine), [successful CI, 27 December 2026](https://github.com/eNudimmud/E-NKI-Engine/actions/runs/52050123870) (build, typecheck, lint and tests).

**Boundary:** experimental implementation; passing tests do not establish sandbox isolation, regulatory compliance or production security.

## Multimodal production — U*TTU Studio

**Problem:** organize AI-assisted filmmaking into a coherent project workflow.

**Approach:** browser-based creative studio, staged production workflow and provider integration.

**Evidence:** [source](https://github.com/eNudimmud/U-TTU-Studio), [successful CI, 27 December 2026](https://github.com/eNudimmud/U-TTU-Studio/actions/runs/52074190939). Unit checks and Chromium, Firefox and WebKit browser tests passed.

**Boundary:** the cited browser tests use a simulated provider; they do not establish paid inference quality.

## Independent report verification — StreamProof

**Problem:** allow a recipient to check a report without relying on a hosted verification service.

**Approach:** signed reports, explicit signer fingerprints, cryptographic commitments and offline verification.

**Evidence:** [public source](https://github.com/eNudimmud/StreamProof-Verifier), [public exercise](https://streamproof-verifier.vercel.app/).

**Boundary:** verification does not establish source completeness, real-world origin or payment. The public exercise is fictional.

---

Development is AI-assisted. These case studies describe project design and repository evidence, not claims of sole manual authorship.
