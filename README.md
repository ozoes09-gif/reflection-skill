# Reflection Skill

An Agent Skill for retrospective analysis of completed project activity, critical qualification of experience, and formalization of reusable knowledge.

**Version:** 0.1.0 (experimental)  
**License:** MIT

## What it does

Reflection examines actual activity, decisions, evidence, outcomes, and existing experience. It distinguishes established findings from interpretations and hypotheses, and preserves applicability conditions and uncertainty.

It is not a generic summary, a planning procedure, or an automatic memory update. The operator retains authority over acceptance and persistent incorporation of the result.

## Installation and use

Clone or download this repository:

```sh
git clone https://github.com/ozoes09-gif/reflection-skill.git
```

For environments supporting Agent Skills, install the entire `reflection/` directory in the environment's supported user or project skills location. Preserve its internal structure. Invoke the skill by name using the environment's supported mechanism.

For environments without native skill discovery, provide all three files to the assistant and explicitly instruct it to apply SKILL.md, using the guide and result template. This is direct application, not native installation.

## Example assignment

> Apply the reflection skill to the completed activity [describe the project, task or period]. Use only [authorized resources]. Select relevant evidence independently. Produce the result using the supplied template in English. Do not modify project resources or persistent memory. Submit the result for review.

## Package

- [SKILL.md](reflection/SKILL.md) — execution contract.
- [Reflection guide](reflection/references/REFLECTION_GUIDE.md) — adaptive analytical guidance.
- [Result template](reflection/assets/REFLECTION_RESULT_TEMPLATE.md) — structured Markdown output.

## Outcomes

- COMPLETED_WITH_EXPERIENCE — qualified experience formalized.
- NO_SIGNIFICANT_INCREMENT — no experience warrants additional formalization.
- LIMITED — meaningful further work is blocked; supported partial findings are retained.

## Status

This is an experimental initial distribution. Effectiveness depends on the executing environment, evidence access, and fidelity to the skill. Native discovery and direct application are distinct integration modes. No universal compatibility or performance guarantee is claimed.

Contributions and feedback are welcome. When reporting trials, distinguish the execution environment, evidence coverage, and observed outcomes; do not include confidential source material.

See [LICENSE](LICENSE) and [CHANGELOG.md](CHANGELOG.md).
