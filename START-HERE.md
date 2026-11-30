# CAASPP & ELPAC Accessibility — organization setup kit

**Version 0.2.0 · 2026–27 source baseline · prepared 2026-11-18 · internal-review/pilot draft**

This kit lets each organization create and maintain a local assistant using its approved AI platform. It does not require public plugin-directory submission. It does not install, provision, share, or publish anything by itself.

**Preview the experience:** [Sample prompts](CAASPP-ELPAC-Sample-Prompts.md) · [Sample response](SAMPLE-RESPONSE.md)

## Choose one route

| Your environment | Start here |
|---|---|
| ChatGPT workspace with plugin import enabled | [ChatGPT setup](packages/chatgpt/SETUP.md) |
| Claude with custom Skills enabled | [Claude setup](packages/claude/SETUP.md) |
| Gemini Gem or Skills workflow | [Gemini setup](packages/gemini/SETUP.md) |
| Source-focused Google notebook (NotebookLM / Gemini Notebook) | [Notebook setup](packages/notebook/SETUP.md) |

The `packages` folder contains the four relevant ZIPs and a short guide for each. Extract this outer kit first. Do not upload the whole kit as a universal plugin or a single knowledge source. Notebook and Gemini setup ZIPs must be extracted for their manual-setup guides; the ChatGPT plugin and Claude skill ZIPs are upload artifacts for their specific import routes.

For a Google-based teacher pilot, start with the notebook edition when the priority is inspecting supporting source passages. That recommendation is based on workflow fit, not a measured claim that one model is more accurate. The notebook instructions preserve three conditional barriers, tiers, concise rationales, cautions, citations, and the warm stacked-entry format.

## Local rollout

1. Assign one local maintainer and confirm the selected AI service and features are approved in your organization.
2. Follow the selected setup guide and verify that all source files are readable.
3. Run [the acceptance prompts](testing/ACCEPTANCE-TESTS.md) in fresh chats; record actual findings using [the feedback form](testing/FEEDBACK-FORM.md).
4. Review results internally. Share with selected colleagues first, then expand only through your organization's permitted controls.
5. Record the local owner, platform/model, installed version, source additions, review date, and update location. Fill in [the local record](LOCAL-DEPLOYMENT-RECORD.md).

## Included material

- Four platform editions based on the same recommendation workflow.
- Eleven original source files and their searchable companions, with unchanged source bytes.
- Contributed implementation insights labeled separately from official guidance.
- Source register, website pointers, icon, sample layout, acceptance prompts, feedback form, release notes, and local review checklist.

Platform instructions were checked against official help pages on 2026-11-18. They were not installed or behavior-tested in ChatGPT, Claude, Gemini, or a Google notebook during this build. Menus and availability depend on account and organizational settings. A valid package does not establish that a model used the right sources.

The content is independently compiled, not an official district, CDE, or ETS tool. Source permissions, update ownership, attribution, and local data handling should be resolved in the organization's release review. See [attribution and reuse](ATTRIBUTION-AND-REUSE.md).
