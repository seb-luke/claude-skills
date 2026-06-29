# seb-luke — Claude Code skills

A personal [Claude Code](https://docs.claude.com/en/docs/claude-code) plugin
marketplace by Sebastian Luca.

## Install

In Claude Code, add this repo as a marketplace, then install the plugin:

```text
/plugin marketplace add seb-luke/claude-skills
/plugin install java-lts-upgrader@seb-luke
```

To update later:

```text
/plugin marketplace update seb-luke
```

## Plugins

### `java-lts-upgrader`

Plans and executes a complete **Java LTS migration** for a Gradle or Maven
service, end to end:

- Asks which **target LTS** to migrate to (latest LTS recommended, two older
  still-supported LTS options, or a custom version).
- Builds an approved **migration plan**, then executes it with coordinated
  agents: upgrade Java + Spring Boot (and the matching Spring Cloud release
  train), align dependencies via **BOMs**, extract/harden test dependencies,
  remediate **CVEs** (including strict pins for unfixed transitive issues), run
  **SAST**, update the build wrapper / **Docker** images / **CI** pipelines.
- **Modernizes the code** to the new Java level and **refreshes documentation**
  (READMEs, guides, Javadoc) that referenced the old JDK or stale facts.
- Validates tests before and after, commits per step, opens a **pull request**,
  and produces an **extended statistics report**.

Once installed, invoke it with `/java-lts-upgrader`, or just ask Claude to
"upgrade this service to the latest Java LTS".

## Repository layout

```text
.
├── .claude-plugin/
│   └── marketplace.json          # marketplace manifest (name: seb-luke)
└── plugins/
    └── java-lts-upgrader/
        ├── .claude-plugin/
        │   └── plugin.json        # plugin manifest
        └── skills/
            └── java-lts-upgrader/
                ├── SKILL.md
                └── resources/
```
