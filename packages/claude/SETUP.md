# Claude organization setup

Unzip the outer kit, but leave `CAASPP-ELPAC-Claude-skill-v0.2.0.zip` zipped for skill upload. It contains one `assessment-accessibility` folder with SKILL.md at its top level and the reference files beneath it.

1. Confirm the organization's Claude settings allow Skills and code execution/file creation. The package contains no executable scripts, but Claude currently requires code execution for Skills.
2. For a pilot, open Customize → Skills, choose the add/create control, choose Upload a skill, and upload the skill ZIP. Enable it.
3. Start a new conversation, explicitly request Assessment Accessibility, and run the kit's acceptance prompts. Verify that references can actually be opened and that citations support the recommendations.
4. On eligible Team/Enterprise plans, a local owner can share the skill with selected colleagues or provision it in Organization settings → Plugins & skills after approval. The exact controls depend on the organization's enabled policies and roles.
5. Review the visible name and description. Replace or update the existing local skill for a new kit release; do not leave multiple indistinguishable versions enabled.

An ordinary chat attachment does not install a skill. This ZIP is not a Claude API deployment or a promise that browser tools are enabled.

Official references, checked 2026-11-18:
- https://support.claude.com/en/articles/12512180-use-skills-in-claude
- https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization
- https://support.claude.com/en/articles/12512198-how-to-create-custom-skills
