# Reviewing Finished Artifacts

A reusable Agent Skill for reviewing completed text, visual artifacts, or a clearly specified portion of one.

The skill focuses on observable review behavior:

- review only the content actually provided and covered;
- keep conclusions within the reviewed scope;
- assess clear, natural, non-mechanical writing;
- distinguish facts, calculations, inference, scenarios, and unknowns;
- apply evidence boundaries without pretending that a citation has been verified;
- translate unfamiliar numbers into useful scale when needed;
- reject tables and visuals that merely repackage information without improving understanding;
- separate material blockers from optional improvements.

The skill is written in Chinese. It is designed to review a complete artifact or a selected section, page, chart, image, or video segment. It does not require a project brief, construction plan, author identity, or the rest of an unsubmitted artifact.

## Files

- `SKILL.md` — the complete Agent Skill
- `LICENSE` — MIT License

## Installation

Copy or clone this repository into a skills directory supported by your agent runtime. For Hermes Agent, one option is:

```bash
git clone https://github.com/someonelxl/reviewing-finished-artifacts.git   ~/.hermes/skills/analysis/reviewing-finished-artifacts
```

Then load the skill by name:

```text
reviewing-finished-artifacts
```

For other Agent Skills-compatible runtimes, place `SKILL.md` in the runtime's normal skill directory.

## Usage

Provide a completed artifact or explicitly identify the portion to review, then request review with this skill. A compliant review reports:

1. actual coverage;
2. `PASS`, `REVISE`, or `BLOCKED`;
3. an overall judgment;
4. precisely located blocking issues;
5. a short list of non-blocking improvements.

A `PASS` applies only to the content actually reviewed.

## Design principles

The repository intentionally contains no calculation engine, schema, automatic skill evolution, routing logic, or project-specific acceptance contract. The skill body stays focused on the review behavior itself.

Its development approach was informed by the compact, behavior-focused, externally validated skill-design principles described by [Microsoft SkillOpt](https://github.com/microsoft/SkillOpt). This repository does not include or depend on SkillOpt code.

## Contributing

Issues and pull requests are welcome. Proposed changes should remain broadly reusable, avoid project-specific rules, and preserve the distinction between material blockers and optional improvements. Changes should be reviewed explicitly rather than learned automatically from prior review outputs.

## License

MIT
