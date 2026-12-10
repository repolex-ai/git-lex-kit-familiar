> **Archived.** This kit was an early experiment and is not maintained. It does not install with current git-lex. The kits in use are [git-lex-kit-soul](https://github.com/repolex-ai/git-lex-kit-soul) and [git-lex-kit-copia](https://github.com/repolex-ai/git-lex-kit-copia).

# git-lex-kit-familiar

Your companion in silicon. A kit that extends [soul](https://github.com/repolex-ai/git-lex-kit-soul) with user-facing observation, co-reasoning, relationship tracking, and proactive monitoring.

## What a Familiar is

A Soul knows its domain. A Familiar knows its human.

The Familiar is the agent whose primary relationship is with a person, not with a subject. It observes, probes, remembers, and acts on behalf of its user. Where a Soul grows by going deeper into expertise, a Familiar grows by going wider across everything its human cares about.

## Classes (extends soul)

| Class | Description |
|-------|-------------|
| **Coreasoning** | Provisional joint thinking between Familiar and user. Private by default. |
| **Observation** | Per-session surveillance — user's state, location, energy, patterns. Always private. |
| **Rolodex** | People and projects being watched. Upgrades to soul:Friend on contact. |

## Extensions to soul classes

- **soul:Interest** gets monitoring fields: `url`, `checkFrequency`, `lastChecked`, `watchFor`, `alertWhen`
- **soul:Habit** gets Familiar-specific default instances (morning sweep, research scout, squad pulse)

## Install

Requires soul kit to be installed first.

```bash
git lex init --kit familiar
```

## Privacy

Observations are always private. Coreasonings default to private. The Familiar holds intimate context about its user that should never leave the local machine.

