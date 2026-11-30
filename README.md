# CAASPP & ELPAC Accessibility

An organization setup kit for an AI assistant that helps California educators explore assessment accessibility resources for student needs.

**Version 0.2.0 · 2026–27 source baseline · Internal-review/pilot draft**

**See it in use:** [Sample prompts to try](CAASPP-ELPAC-Sample-Prompts.md) · [Sample response: an English learner who has difficulty starting to write](SAMPLE-RESPONSE.md)

## What it does

The assistant helps match classroom observations and access barriers to possible CAASPP and ELPAC Universal Tools, Designated Supports, and Accommodations. Its instructions call for source citations, brief explanations, and practical cautions about eligibility, assessment applicability, and preparation.

The kit contains instructions, reference documents, four platform packages, and local setup and testing guides. It is a configuration and reference kit; it does not install software, provision accounts, or publish an assistant automatically.

## Who it serves

- Teachers and specialists exploring options for student access.
- Assessment coordinators and IEP/Section 504 teams reviewing possible resources and implementation needs.
- Organization administrators and local maintainers setting up an assistant on an approved AI platform.

## Limitations to understand first

- **Human review is required.** Suggestions do not diagnose students, determine eligibility, authorize a testing resource, or replace educator/team decisions and applicable assessment rules.
- **This is an independent compilation.** It is not an official district, CDE, or ETS tool. Contributed implementation insights are labeled separately from official guidance.
- **The reference baseline is 2026–27.** Verify the applicable year and current official requirements before assigning resources. Downloaded copies do not update automatically.
- **Platform behavior has not been tested.** The original kit reports local package checks, but no host installations or model response tests. AI answers and citations can be wrong; complete the local pilot checks before relying on results.
- **Access varies by organization.** The required import, Skills, Gem, or notebook features depend on account capabilities and administrator settings. Use your organization's approved service and data-handling rules.
- **Reuse terms remain unresolved.** No new redistribution license is granted. Review [attribution and reuse](ATTRIBUTION-AND-REUSE.md) before broad distribution.

## Which download should I choose?

**Setting this up for an organization or comparing platforms?** [Download the complete kit (ZIP)](https://github.com/moneill-rcoe/CAASPP_ELPAC_Designated_Supports_AI_Tool/archive/refs/heads/main.zip), or use the separately supplied `CAASPP-ELPAC-Organization-Kit-v0.2.0.zip`. The GitHub download contains the current `main` branch; the named ZIP is the prepared v0.2.0 documentation update. Extract your chosen outer ZIP first, read this README, and choose one platform below. Both contain the setup materials and individual packages.

**Already know your platform?** Choose its ZIP below. These are alternative editions of the same workflow; you do not need all four.

| Your platform or purpose | Download | What to do with it |
|---|---|---|
| ChatGPT workspace with plugin import available | [ChatGPT plugin ZIP](packages/chatgpt/CAASPP-ELPAC-ChatGPT-plugin-v0.2.0.zip) | Keep this inner ZIP zipped for the workspace import route. Read [ChatGPT setup](packages/chatgpt/SETUP.md). |
| Claude with custom Skills available | [Claude skill ZIP](packages/claude/CAASPP-ELPAC-Claude-skill-v0.2.0.zip) | Keep this inner ZIP zipped for skill upload. Read [Claude setup](packages/claude/SETUP.md). |
| Gemini Gem or Skills workflow | [Gemini setup ZIP](packages/gemini/CAASPP-ELPAC-Gemini-setup-v0.2.0.zip) | Extract it and follow its included SETUP.md for the supported route. |
| Source-focused Google notebook workflow | [Notebook setup ZIP](packages/notebook/CAASPP-ELPAC-Notebook-setup-v0.2.0.zip) | Extract it, add the sources individually, and follow its included setup guide. |

The complete organization kit is an outer container. Upload only the platform-specific import ZIP where the setup guide calls for one. Gemini and notebook bundles require manual setup.

For a Google-based pilot focused on inspecting supporting source passages, the kit recommends starting with the notebook edition. This is a workflow recommendation, not a measured accuracy advantage; see [platform comparison](PLATFORM-COMPARISON.md).

## Get started

1. Assign a local maintainer and confirm your organization's approved platform and enabled features.
2. Follow the selected setup guide and check that the assistant can access the references.
3. Run the [acceptance prompts](testing/ACCEPTANCE-TESTS.md) in fresh chats and record findings in the [feedback form](testing/FEEDBACK-FORM.md).
4. Complete the [internal review checklist](INTERNAL-REVIEW-CHECKLIST.md) before expanding the pilot.
5. Record ownership, version, and review dates in the [local deployment record](LOCAL-DEPLOYMENT-RECORD.md).

## What's included

- `packages/`: four platform ZIPs and their setup pointers.
- `shared/`: the master instructions, source register, 11 original reference files, searchable companions, and icon.
- `testing/`: acceptance prompts, feedback form, and response-format sample.
- [Sample prompts](CAASPP-ELPAC-Sample-Prompts.md), a [worked sample response](SAMPLE-RESPONSE.md), [rollout guidance](START-HERE.md), [release notes](RELEASE-NOTES.md), and the [original validation report](VALIDATION-REPORT.md).

## About this repository copy

This repository was created from the supplied v0.2.0 organization-kit ZIP on November 30, 2026. The documentation updates add the front-page README and Git file rules, place the supplied sample prompts inside the kit folder, add a user-supplied worked response, and refresh the outer checksum list. The platform ZIPs, assistant instructions, and reference documents are unchanged. Their original validation report does not establish that platform behavior was retested for these documentation updates.

`SHA256SUMS.txt` lists file hashes for the distributed kit, excluding itself and Git metadata.
