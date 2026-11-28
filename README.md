# SmechMobile Coalition: Organization Policy

This repository holds the rules for everything in the **SmechMobile-Coalition**
GitHub organization. If a repository, a branch or a contribution conflicts with
this document, this document wins.

All rules below were confirmed by the organization owner on 2026-11-28.
One item is open and marked **Open**: making the DCO check a required check.

## 1. Repositories

| Repository | What belongs there |
|---|---|
| `pmaports` | The original upstream pmaports repository (postmarketOS, now Nura), kept whole, with its original repository structure. Everything upstream ships is there, with one exception: SM-T220 packages (see below). |
| `smaports` | Everything that lands in SmechMobile and does **not** go to postmarketOS/Nura: our ports, kernels, device packages and patches. |
| `org-policy` | This document. |

**Decided:**
- `pmaports` is the place for the original, unmodified upstream trees. We do not
  put our own work there.
- `pmaports` keeps its **original upstream repository structure**: the same
  directories and layout as upstream, with nothing renamed, moved or
  reorganized. The SM-T220 removal below is the only difference.
- The Samsung Galaxy Tab A7 Lite (SM-T220) packages are **removed from
  `pmaports`**. They live in `smaports`, because the work on them is ours.
- Our own work goes to `smaports`, never to `pmaports`.

## 2. Branches

`smaports` uses all four branches. `pmaports` has no `retrieved` branch:
`retrieved` exists only in `smaports`.

| Branch | Purpose |
|---|---|
| `retrieved` | Scattered work we have found elsewhere (AI-assisted postmarketOS/Nura forks and GitHub repositories) and brought together. Kept for preservation and review, not endorsed. |
| `submissions` | New contributions. Open a pull request against this branch with your new port or change.  |
| `maintained` | Ports that are actively maintained and that we stand behind. |
| `archived` | Ports that are no longer maintained. Kept so the work is not lost. |

**Decided:** these four branches exist and have the purposes above.

**Decided:**
- A contribution enters `submissions` first and is moved to `maintained` only
  when someone commits to maintaining it.
- A port with no maintainer activity for a long period moves to `archived`.
  The exact period is for the owner to set.
- Nothing moves out of `retrieved` without a review of its license and origin.

### Rules for `retrieved`
**Decided:** work found elsewhere is not copied into any of our repositories at
first. The Libre and postmarketOS/Nura community is told about SmechMobile, and
each owner is invited to contribute by opening a pull request against
`submissions`.
- If an owner contributes, the work comes in through that pull request.
- If an owner says no, the work is never copied, and we keep honoring that.
- If an owner does not respond, the work may be placed in `retrieved` after
  **30 days** from the day the owner was notified. This applies only to work
  with a clear license (see below).

**Decided:** the owner is notified first, and the 30 days start from that
notice, not from the day we found the work.

**Decided:** notices are written and sent by an AI assistant (an LLM), one per
repository, on behalf of the organization owner. Each notice says so plainly. A
human reads every reply.

**Decided:** every item in `retrieved` records, in its commit message or a
`PROVENANCE` file: where it came from (URL), who wrote it, the retrieval date,
and its license. Authorship and license files are kept exactly as found.

**Decided:** work without a clear license is never copied, not even into
`retrieved`. It is listed as a link only, and its owner is asked to add a
license.

## 3. Sign-off is required

**Decided:** every commit must carry a `Signed-off-by:` line, as in the
[Developer Certificate of Origin](https://developercertificate.org/).

```
Signed-off-by: Your Name <you@example.com>
```

Commit with `git commit -s`. By signing off you confirm you have the right to
submit the work under the project's license.

Repository settings (web-based commit sign-off) cover only commits made in
GitHub's web editor. Commits pushed from a terminal are not checked by that
setting. **Decided:** an automated DCO check fails any pull request
containing a commit without a `Signed-off-by:` line. It runs in `smaports`
and `org-policy`. **Open:** it is not yet a required check, so maintainers
also look at sign-off by hand until it is.

## 4. AI assistance must be disclosed

SmechMobile welcomes AI-assisted work, and asks for honesty about it.

**Decided:** AI assistance is disclosed, per commit.

**Format**, following kernel-style trailers:

```
Assisted-by: <tool and model>
Signed-off-by: <the human who takes responsibility>
```

- The human who signs off is responsible for the change. An AI tool is never
  the one who signs off.
- Use `Co-authored-by:` only for human co-authors.
- If no AI tool was used, no `Assisted-by:` line is needed.

## 5. Credit upstream

**Decided:**
- Keep original authorship. When bringing in someone else's patches, keep their
  name and email on the commit (`git am` does this).
- Keep every license header and license file.
- Say plainly in the commit message when a patch needed changes to apply, and
  what changed.
- Link the source repository or commit.

## 6. Submitting upstream

**Decided:**
- Before sending anything to an upstream project (postmarketOS/Nura, the Linux
  kernel, or any other), read that project's current contribution and AI
  policies. If it does not accept AI-assisted contributions, do not send it.
- Never send a patch to an upstream project on someone else's behalf without
  their agreement.

## 7. Licensing

**Decided:** upstream code keeps its upstream license.

**Decided:** new original work for ports in `smaports` is licensed under
**GPL-3.0-or-later** (version 3 of the GPL, or any later version). Mark new files
with `SPDX-License-Identifier: GPL-3.0-or-later`.

Work that modifies or derives from upstream code keeps the upstream license,
because we cannot relicense someone else's code. For example, Linux kernel files
and patches stay GPL-2.0-only (or whatever their headers say), and files derived
from MIT-licensed pmaports packaging keep their MIT notice.

## 8. Changing this policy

**Decided:** changes to this policy go through a pull request that the
organization owner approves. Rules marked Decided change only with the owner's
explicit approval.
