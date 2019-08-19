&raquo; [[Home]] &raquo; [[Skills]] &raquo; Configuration

# Configuration

* skill-types: A list of different skill types. These may be used by skill point providers, and used by skills to determine whether the character can use it.

# Skills

Skills are written in JavaScript and placed in the Skills directory. The variable `skill` is read at the end of the execution of the script and loaded by the plugin. The skill must extend `RPKSkill`, and implement the `getName`, `getManaCost`, `getCooldown`, `use` and `canUse` functions. The RPKit core instance is available at the engine scope using the `core` variable.

# Recommended cache sizes

`rpkit_skill_cooldown id`: This should be the maximum amount of players multiplied by the amount of skills they are expected to use maximum

# Permissions

```yml
rpkit.skills.command.skill:
    description: Allows using skills
    default: true
```
