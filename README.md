# SmechMobile Coalition: Organization Policy

This repository holds the rules for everything in the **SmechMobile-Coalition**
GitHub organization. If a repository, a branch or a contribution conflicts with
this document, this document wins.

Rules marked **Decided** come from the organization owner. Rules marked
**Proposed** are drafts that still need the owner's confirmation. Nothing marked
Proposed is in force yet.

## 1. Repositories

| Repository | What belongs there |
|---|---|
| `pmaports` | The original upstream pmaports repository (postmarketOS, now Nura), kept whole. Everything upstream ships is there, with one exception: SM-T220 packages (see below). |
| `smaports` | Everything that lands in SmechMobile and does **not** go to postmarketOS/Nura: our ports, kernels, device packages and patches. |
| `org-policy` | This document. |

**Decided:**
- `pmaports` is the place for the original, unmodified upstream trees. We do not
  put our own work there.
- The Samsung Galaxy Tab A7 Lite (SM-T220) packages are **removed from
  `pmaports`**. They live in `smaports`, because the work on them is ours.
- Our own work goes to `smaports`, never to `pmaports`.

## 2. Branches

Both `pmaports` and `smaports` use these branches.

| Branch | Purpose |
|---|---|
| `retrieved` | Scattered work we have found elsewhere (AI-assisted postmarketOS/Nura forks and GitHub repositories) and brought together. Kept for preservation and review, not endorsed. |
| `submissions` | New contributions. Open a pull request against this branch with your new port or change. *(Proposed name; the owner has not named this branch yet.)* |
| `maintained` | Ports that are actively maintained and that we stand behind. |
| `archived` | Ports that are no longer maintained. Kept so the work is not lost. |

**Decided:** these four branches exist and have the purposes above.

**Proposed:**
- A contribution enters `submissions` first and is moved to `maintained` only
  when someone commits to maintaining it.
- A port with no maintainer activity for a long period moves to `archived`.
  The exact period is for the owner to set.
- Nothing moves out of `retrieved` without a review of its license and origin.

### Rules for `retrieved`
**Proposed:** every item brought into `retrieved` records, in its commit message
or a `PROVENANCE` file: where it came from (URL), who wrote it, the retrieval
date, and its license. Authorship and license files are kept exactly as found.
If the license is missing or unclear, it stays out of the other branches until
that is resolved.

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
setting. **Proposed:** add an automated DCO check that fails any pull request
containing a commit without a `Signed-off-by:` line.

## 4. AI assistance must be disclosed

SmechMobile welcomes AI-assisted work, and asks for honesty about it.

**Decided:** AI assistance is disclosed, per commit.

**Proposed format**, following kernel-style trailers:

```
Assisted-by: <tool and model>
Signed-off-by: <the human who takes responsibility>
```

- The human who signs off is responsible for the change. An AI tool is never
  the one who signs off.
- Use `Co-authored-by:` only for human co-authors.
- If no AI tool was used, no `Assisted-by:` line is needed.

## 5. Credit upstream

**Proposed:**
- Keep original authorship. When bringing in someone else's patches, keep their
  name and email on the commit (`git am` does this).
- Keep every license header and license file.
- Say plainly in the commit message when a patch needed changes to apply, and
  what changed.
- Link the source repository or commit.

## 6. Submitting upstream

**Proposed:**
- Before sending anything to an upstream project (postmarketOS/Nura, the Linux
  kernel, or any other), read that project's current contribution and AI
  policies. If it does not accept AI-assisted contributions, do not send it.
- Never send a patch to an upstream project on someone else's behalf without
  their agreement.

## 7. Licensing

**Decided:** upstream code keeps its upstream license.

**Not yet decided:** the license for new original files in `smaports`. The
owner will choose one and record it here. Until then, new files carry the
license of the project they modify (for example GPL-2.0 for Linux kernel files).

## 8. Changing this policy

**Proposed:** changes to this policy go through a pull request that the
organization owner approves. Rules marked Decided change only with the owner's
explicit approval.
