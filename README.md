# skills

This repository is the **NeatPlatform plugin marketplace**.
It hosts reusable skills, commands, agents, and hooks, packaged as plugins, so
individuals and consumer repositories can install only what is relevant to their work.

Skills are grouped into plugins by functionality and consumers only pull in what they need.

## Quick Start

### Install Manually

Run these commands inside your agent's session:

```
/plugin marketplace add neatplatform/skills   # Add the marketplace once
/plugin marketplace list neatplatform-skills  # Browse everything available
/plugin install dev@neatplatform-skills       # Install the plugin you need
```

**Note:** Because this is a private repository,
make sure your git credentials are configured before adding the marketplace.

### Enable Automatically For a Repository

To give everyone on a repo these skills without manual setup,
commit the following to the consuming repo's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "neatplatform-skills": {
      "source": {
        "source": "github",
        "repo": "neatplatform/skills"
      }
    }
  },
  "enabledPlugins": {
    "dev@neatplatform-skills": true
  }
}
```

### Pick Up Updates

When a new version of a plugin is merged here, consumers do not need to change anything in their repositories.
Installed plugins are cached per user, not committed, so each user pulls updates in their own session:

```
claude plugin marketplace update neatplatform-skills  # Refresh the marketplace catalog
claude plugin update dev@neatplatform-skills          # Update an installed plugin to the latest version
```

Then restart the session to load the new version.
Updates are only detected when the plugin's `version` is bumped.

## Available Plugins

| Plugin  | Description                                                                       |
|---------|-----------------------------------------------------------------------------------|
| `dev`   | General-purpose developer skills for coding and managing repositories             |
| `go`    | Go development skills for scaffolding, generating code, and managing dependencies |
| `infra` | Infrastructure skills for provisioning and maintaining cloud resources            |

## Adding New Skills

Skills live under a plugin's `skills/` directory, one subdirectory per skill:
`plugins/<plugin>/skills/<skill-name>/SKILL.md`.

  1. Pick the plugin that best matches the skill's functional area
     (`dev`, `infra`, etc.), or propose a new plugin if none fit.
  2. Create a new directory under that plugin's `skills/` folder,
     named after the skill, containing a `SKILL.md`.
  3. Write `SKILL.md` with frontmatter (`name` and a `description`
     that states what the skill does and when to use it, since that's what Claude matches against)
     followed by the step-by-step instructions the skill should follow.
  4. Bump the `version` field in that plugin's `.claude-plugin/plugin.json` (semver),
     so consumers know the plugin changed and pick up the update.

## CI Checks

CI checks run on `pull_request` and `merge_queue` events, but only when the target branch is `main`.

**Why not on push to main?**

This repo uses merge queue, so all PRs land on `main` through the queue — running checks at that point would be redundant.

**Why not on other branches?**

Branches not targeting `main` skip CI checks entirely to reduce unnecessary runner usage.

## Resources

  - [Create and distribute a plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces)
  - [Manage plugins for your organization](https://support.claude.com/en/articles/13837433-manage-plugins-for-your-organization)
