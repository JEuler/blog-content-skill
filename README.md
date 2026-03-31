# blog-content-creator

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) for end-to-end blog content creation on multilingual Next.js landing pages.

## What it does

1. **Audits** existing blog posts for topic coverage and keyword gaps
2. **Proposes** SEO-optimized article topics with outlines and target keywords
3. **Writes** the article in the default locale, matching your project's established template
4. **Translates** to all supported locales using parallel agents
5. **Generates** a hero image via Gemini MCP (`gemini-generate-image`)
6. **Verifies** the build passes with the new content

The skill auto-detects your project structure (blog directory, locales, frontmatter schema, content style, image paths) so it works across different landing pages without configuration.

## Install

### Symlink (recommended for local use)

```bash
ln -s /path/to/blog-content-skill/skills/blog-content-creator ~/.claude/skills/blog-content-creator
```

### Manual

Copy `skills/blog-content-creator/SKILL.md` into `~/.claude/skills/blog-content-creator/`.

## Requirements

- A Next.js project with MDX blog posts and i18n support
- Gemini MCP server configured (for image generation)

## Usage

Just ask Claude Code to write a blog post, propose topics, or analyze keyword gaps. The skill triggers automatically.

Examples:
- "What should we write about next?"
- "Create a new blog article"
- "Analyze keyword gaps in our blog"

## License

MIT
