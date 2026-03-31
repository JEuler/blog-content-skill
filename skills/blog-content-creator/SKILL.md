---
name: blog-content-creator
description: Use when creating new blog articles for a multilingual Next.js landing page, proposing blog topics, analyzing keyword gaps in existing content, or generating multilingual MDX blog posts with hero images
---

# Blog Content Creator

## Overview

End-to-end blog content creation for multilingual Next.js landing pages. Analyzes existing posts for topic/keyword gaps, proposes SEO-optimized article ideas, writes MDX content in all supported locales, and generates a hero image via Gemini MCP.

## When to Use

- User asks to "write a blog post", "create an article", "add blog content"
- User wants blog topic ideas or keyword gap analysis
- User says "what should we write about next"
- User wants to expand the blog with new content

## When NOT to Use

- Editing existing blog posts (just edit the MDX directly)
- Changing blog layout/components (that's frontend work)
- SEO audits of the whole site (use the seo skills instead)

## Phase 0: Discover Project Structure

Before doing anything, auto-detect the blog setup from the current project:

1. **Read `CLAUDE.md`** at the project root for architecture docs
2. **Detect blog content directory:** Look for `content/blog/`, `posts/`, `src/content/`, `blog/` etc.
3. **Detect locales:** Check `messages/`, `locales/`, i18n config, or middleware for supported languages
4. **Detect naming convention:** Inspect existing MDX filenames for the locale pattern (e.g., `{slug}.{locale}.mdx` vs `{locale}/{slug}.mdx`)
5. **Read blog utilities** (e.g., `src/lib/blog.ts`) to understand frontmatter schema and content loading
6. **Read 2-3 existing posts** (default locale) to extract:
   - Frontmatter fields used (title, date, excerpt, author, image, related, etc.)
   - Content structure (heading hierarchy, CTA style, disclaimers)
   - Writing tone and style
   - Image path conventions
7. **Check image storage:** Where blog images live (`public/images/blog/`, `public/blog/`, etc.)

**Store all discovered values and use them throughout the remaining phases.**

## Workflow

```dot
digraph blog_creation {
  rankdir=TB;
  "0. Discover project" -> "1. Audit existing posts";
  "1. Audit existing posts" -> "2. Keyword gap analysis";
  "2. Keyword gap analysis" -> "3. Propose article topics";
  "3. Propose article topics" -> "User approves topic?" [style=dashed];
  "User approves topic?" -> "4. Write default-locale article" [label="yes"];
  "User approves topic?" -> "3. Propose article topics" [label="no, revise"];
  "4. Write default-locale article" -> "User approves draft?" [style=dashed];
  "User approves draft?" -> "5. Translate to remaining locales" [label="yes"];
  "User approves draft?" -> "4. Write default-locale article" [label="no, revise"];
  "5. Translate to remaining locales" -> "6. Generate hero image";
  "6. Generate hero image" -> "7. Verify build";
}
```

## Phase 1: Audit & Analysis

Scan all existing blog posts to build a topic map:

1. **Read all default-locale MDX files** in the blog content directory
2. **Extract from each post:**
   - Title, slug, date, keywords (from title + headings + content)
   - Related/cross-linked posts
3. **Categorize into theme clusters** based on the project's domain (derive themes from existing content, don't assume categories)
4. **Identify gaps:** Topics with thin coverage or missing subtopics
5. **Check keyword opportunities:** Search the web for trending keywords in the project's niche not yet covered

**Output:** Present a summary table of existing coverage and 3-5 proposed topics with rationale.

## Phase 2: Topic Proposal

For each proposed topic, provide:

| Field | Details |
|-------|---------|
| **Slug** | URL-friendly slug matching project naming conventions |
| **Title** | SEO-optimized, 50-70 characters |
| **Target keywords** | Primary (1) + secondary (3-5) |
| **Excerpt** | 150-160 characters for meta description |
| **Outline** | 4-6 H2/H3 sections with bullet points |
| **Related posts** | 2-3 existing slugs to cross-link |
| **Why this topic** | Gap it fills, search volume rationale |

**STOP and ask the user** which topic to proceed with (or let them modify).

Also ask for the **article date** (default: today's date). The user may want a specific publish date.

## Phase 3: Write Default-Locale Article

**Match the project's established patterns exactly.** Use the frontmatter schema, content structure, tone, and conventions discovered in Phase 0.

### Frontmatter

Replicate the exact fields from existing posts. Common pattern:

```yaml
---
title: "Article Title Here"
date: "YYYY-MM-DD"        # Use the date confirmed with the user
excerpt: "150-160 char description"
author: "[match existing author convention]"
related: ["slug-1", "slug-2", "slug-3"]
image: "[match existing image path pattern]"
---
```

### Content Structure

Mirror the structure found in existing posts. Typical pattern:

1. **Hook** (1-2 paragraphs): Relatable scenario or question, establish the problem
2. **Core sections** (3-5x H2 headings):
   - Domain-relevant explanations backed by evidence/research
   - Actionable techniques with numbered/bullet lists
   - Internal links to related posts using the project's link format
3. **Product integration**: Natural, non-pushy mentions of the app/product (1-2 per article)
4. **Conclusion** (1-2 paragraphs): Summarize key takeaways, soft CTA
5. **Disclaimer/footer**: Replicate any standard footer from existing posts (e.g., medical disclaimer, legal notice)

### Writing Style

- Match the tone of existing articles (analyze 2-3 posts for voice)
- Keep evidence-based and actionable
- Length: 1,200-1,800 words (or match existing post lengths)
- No em dashes (use colons, commas, or semicolons instead)

**STOP and show the draft** to the user for approval before translating.

## Phase 4: Translate to All Locales

Create locale-specific MDX files for every supported locale detected in Phase 0.

### Translation Rules

- Translate title, excerpt, and all body content
- Keep `date`, `author`, `related`, `image`, and other non-text fields identical across locales
- Keep internal link paths unchanged (locale routing is handled by the framework)
- Translate any disclaimers/footers appropriately
- Adapt cultural references where needed (don't just transliterate)
- Maintain the same heading structure (H2/H3 hierarchy)

**Use parallel agents** to translate multiple locales simultaneously for speed.

## Phase 5: Generate Hero Image

Use Gemini MCP `gemini-generate-image` tool to create the blog hero image.

### Image Requirements

- **Aspect ratio:** `16:9` (standard blog hero)
- **Resolution:** `2K`
- **Style:** Clean, modern illustration or soft photography style matching existing blog images
- **No text in the image** (text overlays are handled by the blog UI)
- **Theme:** Should visually represent the article topic
- **Palette:** Match the project's brand colors (inspect existing images or site theme)

### Image Prompt Pattern

```
A [style matching existing images] depicting [topic visual metaphor].
[Brand-appropriate color palette] tones, clean modern design, no text.
[Project domain] theme.
```

**Save the generated image** to the project's blog image directory, matching the path specified in frontmatter.

### Image Optimization (Required)

Gemini generates large images (2-3MB+) that are too heavy for web. Always optimize after generation:

1. **Check actual file type:** Gemini may output JPEG with a `.png` extension. Run `file <image>` to verify.
2. **Resize:** Scale down to 1600x900 (sufficient for blog heroes, matches 16:9).
3. **Compress:**
   - For PNG: `magick <input> -resize 1600x900 <resized>.png && pngquant --quality=65-80 --speed 1 --strip --force --output <final>.png <resized>.png && optipng -o5 -quiet <final>.png`
   - For JPEG: `magick <input> -resize 1600x900 -quality 80 -strip <final>.jpg`
4. **Target size:** Under 500KB (check existing blog images with `ls -lhS` for reference).
5. **Verify format matches extension:** If frontmatter says `.png`, the file must be actual PNG, not a renamed JPEG.

Tools required: `imagemagick`, `pngquant`, `optipng` (install via `brew install imagemagick pngquant optipng` if missing).

## Phase 6: Verify

1. Run the project's build command (e.g., `npm run build`) to confirm all MDX files parse correctly
2. Check that the new post appears in the blog listing
3. Verify the image loads at the expected path

## Common Mistakes

- **Forgetting a locale:** Create files for ALL supported locales, not just the default
- **Wrong image path:** Must match the `image` field in frontmatter exactly
- **Missing related posts:** Always cross-link to 2-3 existing articles
- **Too salesy:** Product mentions should feel natural, not like ads
- **Exceeding excerpt length:** Keep excerpts at 150-160 characters
- **Inventing frontmatter fields:** Only use fields that existing posts use
- **Wrong file naming:** Match the exact `{slug}.{locale}.mdx` (or whatever) pattern from existing files
- **Using em dashes:** Use colons or commas instead
- **Skipping image optimization:** Gemini outputs 2-3MB images; always resize and compress to under 500KB
- **Wrong file format:** Gemini may save JPEG as .png; always verify with `file` command and convert if needed
