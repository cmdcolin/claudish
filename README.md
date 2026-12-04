# claudish

Skills for Claude Code.

| Skill | Use it for |
|---|---|
| [anti-ai-writing-tropes](skills/anti-ai-writing-tropes/SKILL.md) | Writing and reviewing docs, comments, captions, CLAUDE.md files and chat answers. A checklist of the habits that make prose read as generated, each with a rewrite. |
| [user-guide-audit](skills/user-guide-audit/SKILL.md) | Cutting, merging and reordering a product's user guide, FAQ and feature pages, with screenshots in place of the paragraphs that describe the screen. |

Each skill's `SKILL.md` holds its checklist and documents the script beside it.

## anti-ai-writing-tropes

The checklist covers definitions, stance and agency, sentence shapes, openings
and closings, transitions, headings, comments and register. Each habit comes
with a rewrite that keeps every fact, and two of the habits are worth fixing
first.

**Contrastive framing.** A sentence defines a thing against an alternative
the reader never raised. The rewrite states the fact and drops the
alternative.

> It's not a cache. It's a log. → It is a log.
>
> The CLI doesn't just fetch the page, it caches it. → The CLI fetches the page
> and caches it.
>
> Each cache entry is stamped with an expiry time, not compared against the
> source. → Each cache entry is stamped with an expiry time.

**Inanimate agency.** A file, log or function knows, remembers or wants
something. The rewrite names the actor or uses a verb of description, such as
lists, contains or marks.

> The lockfile knows which versions to install. → The lockfile lists the
> versions to install.
>
> The log remembers every request. → The log contains every request.

The rest of the checklist works the same way, as with a run of short
sentences or an aphorism that closes a section:

> The parser reads the header. It checks the version. It rejects old files. →
> The parser reads the version from the header and rejects old files.
>
> The rate limit counts retries. A retry is still a request. → The rate limit
> counts retries as requests.

[`scan.sh`](skills/anti-ai-writing-tropes/scan.sh) splits the Markdown, MDX,
LaTeX, reStructuredText and plain-text files under a path into sentences and
prints each sentence that matches a trope, labeled with its section of the
checklist:

```
[register] docs/intro.md:1:The parser is robust and leverages a comprehensive cache.
[coldstart] docs/intro.md:3:It runs the same engine as the app.
```

A hit is a lead to read in context, and some hits are fine as written.
`scan.sh --summary` counts the hits per file and label instead.

## user-guide-audit

The audit cuts what the interface already says, merges pages that answer the
same question, orders sections the way a newcomer uses the product, and puts
a screenshot where a paragraph described the screen:

> This section describes the modulation system, which provides several ways
> to animate parameters. → Click **+ mod** on a row to add a slow drift to
> that control.
>
> A paragraph that walks through every button in a panel → A screenshot of the
> panel, with the labels in its alt text.

[`walls.sh`](skills/user-guide-audit/walls.sh) prints the words and figures on
each Markdown page under a path, then marks:

- `[wall]` a paragraph or bullet over four lines
- `[bare]` a section of 150 words or more with no figure
- `[alt]` an image with no alt text
- `[orphan]` a page no other page links to
- `[overlap]` a heading that appears on two pages

```
page                     words figs
docs/getting-started.md    467    6
docs/faq.md                 15    0

[wall] docs/getting-started.md:5: 5 lines: The first time you open the app...
[bare] docs/getting-started.md:3: 183 words, no figure: ## Your first project
[orphan] docs/faq.md
[overlap] "install": docs/faq.md, docs/getting-started.md
```

## Install

As a plugin:

```
/plugin marketplace add cmdcolin/claudish
/plugin install claudish@claudish
```

Or copy a skill into your personal skills directory:

```sh
git clone https://github.com/cmdcolin/claudish
cp -r claudish/skills/anti-ai-writing-tropes claudish/skills/user-guide-audit ~/.claude/skills/
```

Claude loads a skill when its description matches the task, or when you ask for
it by name, e.g. "review README.md with the anti-ai-writing-tropes skill".

## References

- [tropes.fyi](https://tropes.fyi), its [directory](https://tropes.fyi/directory)
  and [The Writing Whip](https://tropes.fyi/whip) by
  [Ossama Chaib](https://ossama.is): most of the general tropes.
- [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1)
  and [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5)
  (Anthropic): the figure-of-speech test, density, padding, outcome-first
  reports and positive examples over prohibitions.
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing):
  promotional vocabulary, vague attribution and present-participle synthesis.
- The writing guides in [videoskillet](https://github.com/cmdcolin/videoskillet/blob/main/docs/WRITING.md)
  and [react-msaview](https://github.com/GMOD/JBrowseMSA/blob/main/docs/WRITING.md),
  where most of the technical-prose patterns first appeared.
