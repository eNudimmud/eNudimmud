# Engineering notes

[Profile](../README.md) · [Project index](README.md) · [Contact](https://enudimmud.github.io/helvetic-vault/en/contact/)

These are five design decisions from my projects. I use AI tools to help me write and review code. The source links below point to the revisions discussed here.

[Voice](#hermes-avatar) · [Approval](#enki-engine) · [Mobile](#blender-cloud-agent) · [Verification](#streamproof) · [Film](#uttu-studio)

## Hermes Avatar

**What should make an avatar start speaking?**

Hermes can stream several words while the speech service is still preparing the first sound. In [E\*NKI Avatar](https://github.com/eNudimmud/E-NKI-AVATAR), text events feed speech synthesis. The browser measures the audio sent to the speakers and uses its level to blend three mouth shapes. This gives a visual rhythm to speech. It does not identify phonemes from audio.

When I interrupt a turn, the plugin stops local playback before asking Hermes to interrupt the session. That order matters when the network is slow.

[Follow the text stream](https://github.com/eNudimmud/E-NKI-AVATAR/blob/1b73db3633f8647524ca90b6f6d98e6baa33e995/dashboard/dist/index.js#L659-L691) · [Inspect playback](https://github.com/eNudimmud/E-NKI-AVATAR/blob/1b73db3633f8647524ca90b6f6d98e6baa33e995/dashboard/dist/index.js#L450-L485) · [Inspect interruption](https://github.com/eNudimmud/E-NKI-AVATAR/blob/1b73db3633f8647524ca90b6f6d98e6baa33e995/dashboard/dist/index.js#L979-L987)

**Try it without a Hermes account.** With Git and Node.js 22.13 or later, these two checks need no npm install.

```sh
git clone https://github.com/eNudimmud/E-NKI-AVATAR.git
cd E-NKI-AVATAR
node scripts/validate-avatar2d.mjs
node --check dashboard/dist/index.js
```

The [recorded build](https://github.com/eNudimmud/E-NKI-AVATAR/actions/runs/33997643600) checks the five WebP assets and JavaScript syntax. The [four package tests](https://github.com/eNudimmud/E-NKI-AVATAR/blob/1b73db3633f8647524ca90b6f6d98e6baa33e995/tests/plugin-package.test.mjs) exercise registration and rendering with a simulated host. Live transcription and speech synthesis require a configured Hermes session.

## ENKI Engine

**What happens when an agent proposes a send and nobody signs off?**

In [E\*NKI Engine](https://github.com/eNudimmud/E-NKI-Engine), a skill proposes an action. The runtime checks its scope, policy and human approval requirements. The final outbound step is separate from preparing a result.

The [missing-signer test](https://github.com/eNudimmud/E-NKI-Engine/blob/b5a2d49380a87a0f8c20dcaf4a3df1a0f90fa7f2/test/barrier.test.ts#L47-L58) uses a fake payment skill. Sending would create a marker file. The test checks that the runtime escalates, leaves the verified record empty and never creates that file. It exercises the runtime's approval path with a local fixture.

[Approval check](https://github.com/eNudimmud/E-NKI-Engine/blob/b5a2d49380a87a0f8c20dcaf4a3df1a0f90fa7f2/core/runtime.ts#L155-L188) · [Outbound step](https://github.com/eNudimmud/E-NKI-Engine/blob/b5a2d49380a87a0f8c20dcaf4a3df1a0f90fa7f2/core/runtime.ts#L205-L226) · [Build, lint and tests](https://github.com/eNudimmud/E-NKI-Engine/actions/runs/52050123870)

## Blender Cloud Agent

**What if the server creates a project just as the phone loses its connection?**

I built [Blender Cloud Agent](https://github.com/eNudimmud/Blender-Cloud-Agent) for a single user working from a phone. You can review a scene before sending it to a server that runs Blender. The browser keeps a pending request key so a retry can recover the existing project.

The [lost-response test](https://github.com/eNudimmud/Blender-Cloud-Agent/blob/0a322733d09a9a2838416300bbf13a017b939f81/tests/e2e/mobile.spec.js#L171-L191) lets the server return HTTP 201, drops the response and taps retry. It then checks that the project count increased by exactly one.

[Android interface](https://github.com/eNudimmud/Blender-Cloud-Agent/blob/main/docs/images/android-workspace.webp) · [Validation record](https://github.com/eNudimmud/Blender-Cloud-Agent/blob/0a322733d09a9a2838416300bbf13a017b939f81/docs/VALIDATION.md) · [Main branch checks](https://github.com/eNudimmud/Blender-Cloud-Agent/actions/runs/39470070262)

The checks include a real Blender render, container restarts and browser tests with Android emulation. The scene editor supports cubes, cylinders and spheres.

## StreamProof

**Can the total be right when two people are paid the wrong amounts?**

Open the fictional [CHF 450 exercise](https://github.com/eNudimmud/StreamProof-Verifier/blob/main/StreamProof-Exercice.pdf) and compare rows 2 and 4. One is CHF 50 short and the other is CHF 50 over. The two differences disappear if you compare only the totals.

The [test fixture](https://github.com/eNudimmud/StreamProof-Verifier/blob/0126fa23a631ba5103d7eacb420ff09a2c09f97a/tests/certificat.test.mjs#L15-L34) checks the row differences, the unchanged total and the distinction between a verified example and a client certificate. The report alone cannot tell you whether the source data was complete or money changed hands.

[Public verifier](https://github.com/eNudimmud/StreamProof-Verifier) · [Offline instructions](https://github.com/eNudimmud/StreamProof-Verifier#vérifier-hors-ligne)

## UTTU Studio

**How do you test a film workflow without paying for every browser run?**

[U\*TTU Studio](https://github.com/eNudimmud/U-TTU-Studio) follows a shot from a storyboard through production and editing. In the [V1 development work](https://github.com/eNudimmud/U-TTU-Studio/pull/433), a simulated provider lets browser tests exercise the interface without a paid generation request.

The [three-browser run](https://github.com/eNudimmud/U-TTU-Studio/actions/runs/52074190939) covers Chromium, Firefox and WebKit on the revision in PR #433. Its result applies to that revision and simulated provider. It tells us nothing about the quality of a paid render.

[Back to the projects](README.md) · [Profile](../README.md)
