# blog-writing-with-claude

A Claude skill that makes blog posts follow two rules:

- Every paragraph gets its own subheading.
- No emojis or decorative symbols.

## What's inside

| File | Description |
|---|---|
| `skills/blog-writing/SKILL.md` | The skill itself (the file that holds the rules) |
| `blog-plugin.zip` | A plugin bundling the skill and a `/blog` command |

## Install: Claude on the web (skill)

1. Download `SKILL.md` from `skills/blog-writing/` and put it in a folder named `blog-writing`.
2. Zip that folder. When you open the zip, you should see `blog-writing/SKILL.md`.
3. On claude.ai, go to Customize, Skills, the + button, Create skill, then Upload a skill.
4. Select the zip file and make sure the skill is turned on.

## Install: Claude on the web (plugin)

1. Download `blog-plugin.zip` from this repository.
2. On claude.ai, go to Customize, Plugins, Add, then Upload plugin, and upload the zip.
3. Type `/` in a chat to see the `/blog` command.

## Install: Claude Code (terminal)

```bash
npx skills@latest add JapanFootsteps/blog-writing-with-claude --skill blog-writing
```

## Usage

- `Write a blog post about getting started with game development`
- `/blog What I learned in my first month as a junior developer` (with the plugin installed)

## License

MIT
